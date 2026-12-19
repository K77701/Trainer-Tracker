# Networking: one Dio client with token refresh

Adapt to the project's providers (codegen or manual). Check the installed `dio` version (5.x API shown).

## Token storage

```dart
class TokenStorage {
  TokenStorage(this._storage);
  final FlutterSecureStorage _storage;
  String? _accessToken;                       // access token kept in memory only

  String? get accessToken => _accessToken;
  Future<String?> readRefreshToken() => _storage.read(key: 'refresh_token');

  Future<void> save({required String access, required String refresh}) async {
    _accessToken = access;
    await _storage.write(key: 'refresh_token', value: refresh);
  }

  Future<void> clear() async {
    _accessToken = null;
    await _storage.delete(key: 'refresh_token');
  }
}
```

## Auth interceptor

```dart
class AuthInterceptor extends QueuedInterceptor {
  AuthInterceptor({required this.tokens, required this.refreshDio, required this.onSessionExpired, required this.dio});

  final TokenStorage tokens;
  final Dio refreshDio;          // separate Dio WITHOUT this interceptor, same baseUrl
  final Dio dio;                 // the main client, used to retry
  final void Function() onSessionExpired;

  static const _skipAuth = {'/api/v1/auth/login', '/api/v1/auth/refresh', '/api/v1/auth/register'};

  @override
  void onRequest(RequestOptions options, RequestInterceptorHandler handler) {
    final token = tokens.accessToken;
    if (token != null && !_skipAuth.contains(options.path)) {
      options.headers['Authorization'] = 'Bearer $token';
    }
    handler.next(options);
  }

  @override
  Future<void> onError(DioException err, ErrorInterceptorHandler handler) async {
    final is401 = err.response?.statusCode == 401;
    final alreadyRetried = err.requestOptions.extra['retried'] == true;
    if (!is401 || alreadyRetried || _skipAuth.contains(err.requestOptions.path)) {
      return handler.next(err);
    }

    // QueuedInterceptor: other 401s wait here, then reuse the fresh token.
    final sentToken = (err.requestOptions.headers['Authorization'] as String?)?.replaceFirst('Bearer ', '');
    if (tokens.accessToken != null && tokens.accessToken != sentToken) {
      return _retry(err, handler);            // someone already refreshed
    }

    final refresh = await tokens.readRefreshToken();
    if (refresh == null) return _expire(err, handler);
    try {
      final res = await refreshDio.post('/api/v1/auth/refresh', data: {'refresh_token': refresh});
      await tokens.save(access: res.data['access_token'], refresh: res.data['refresh_token']);
      return _retry(err, handler);
    } on DioException {
      return _expire(err, handler);
    }
  }

  Future<void> _retry(DioException err, ErrorInterceptorHandler handler) async {
    final opts = err.requestOptions
      ..headers['Authorization'] = 'Bearer ${tokens.accessToken}'
      ..extra['retried'] = true;
    try {
      handler.resolve(await dio.fetch(opts));
    } on DioException catch (e) {
      handler.next(e);
    }
  }

  Future<void> _expire(DioException err, ErrorInterceptorHandler handler) async {
    await tokens.clear();
    onSessionExpired();                       // auth notifier -> router redirects to /login
    handler.next(err);
  }
}
```

## Dio provider

```dart
Dio buildDio({required AppConfig config, required TokenStorage tokens, required void Function() onExpired, required Locale Function() locale}) {
  final base = BaseOptions(
    baseUrl: config.apiBaseUrl,               // from the flavor
    connectTimeout: const Duration(seconds: 10),
    receiveTimeout: const Duration(seconds: 20),
    contentType: Headers.jsonContentType,
  );
  final dio = Dio(base);
  final refreshDio = Dio(base);
  dio.interceptors.addAll([
    InterceptorsWrapper(onRequest: (o, h) { o.headers['Accept-Language'] = locale().languageCode; h.next(o); }),
    AuthInterceptor(tokens: tokens, refreshDio: refreshDio, dio: dio, onSessionExpired: onExpired),
    if (kDebugMode) LogInterceptor(requestHeader: false, requestBody: false, responseBody: false),
  ]);
  return dio;
}
```

## Error mapping (once, in the data layer)

```dart
sealed class Failure {
  const Failure(this.code);
  final String code;                          // stable code from the API, e.g. 'course_not_found'
}
final class OfflineFailure extends Failure { const OfflineFailure() : super('offline'); }
final class UnauthorizedFailure extends Failure { const UnauthorizedFailure() : super('unauthorized'); }
final class ForbiddenFailure extends Failure { const ForbiddenFailure() : super('forbidden'); }
final class NotFoundFailure extends Failure { const NotFoundFailure(super.code); }
final class ConflictFailure extends Failure { const ConflictFailure(super.code); }
final class ValidationFailure extends Failure {
  const ValidationFailure(this.fieldErrors) : super('validation_error');
  final Map<String, String> fieldErrors;
}
final class ServerFailure extends Failure { const ServerFailure() : super('server_error'); }

Failure mapDioError(DioException e) {
  switch (e.type) {
    case DioExceptionType.connectionTimeout:
    case DioExceptionType.receiveTimeout:
    case DioExceptionType.sendTimeout:
    case DioExceptionType.connectionError:
      return const OfflineFailure();
    default:
      final status = e.response?.statusCode;
      final body = e.response?.data;
      final code = body is Map ? (body['code'] as String? ?? 'unknown') : 'unknown';
      return switch (status) {
        401 => const UnauthorizedFailure(),
        403 => const ForbiddenFailure(),
        404 => NotFoundFailure(code),
        409 => ConflictFailure(code),
        422 => ValidationFailure({
            for (final err in (body is Map ? body['errors'] as List? ?? const [] : const []))
              (err as Map)['field'] as String: err['message'] as String,
          }),
        _ => const ServerFailure(),
      };
  }
}
```

The UI maps `Failure.code` to an ARB message (`l10n.errorCourseNotFound`), with a generic fallback.
