# SQLAlchemy 2.x and Alembic patterns

## Base with naming convention

```python
from datetime import datetime
from sqlalchemy import DateTime, MetaData, func
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column

NAMING = {
    "ix": "ix_%(column_0_label)s",
    "uq": "uq_%(table_name)s_%(column_0_name)s",
    "ck": "ck_%(table_name)s_%(constraint_name)s",
    "fk": "fk_%(table_name)s_%(column_0_name)s_%(referred_table_name)s",
    "pk": "pk_%(table_name)s",
}

class Base(DeclarativeBase):
    metadata = MetaData(naming_convention=NAMING)
    type_annotation_map = {datetime: DateTime(timezone=True)}   # every datetime column is timestamptz

class TimestampMixin:
    created_at: Mapped[datetime] = mapped_column(server_default=func.now())
    updated_at: Mapped[datetime] = mapped_column(server_default=func.now(), onupdate=func.now())
```


## Model with constraints

```python
import uuid
from sqlalchemy import BigInteger, CheckConstraint, ForeignKey, Identity, Index, String, UniqueConstraint, text
from sqlalchemy.orm import Mapped, mapped_column, relationship

class Event(TimestampMixin, Base):
    __tablename__ = "events"
    __table_args__ = (
        CheckConstraint("end_at > start_at", name="end_after_start"),
        CheckConstraint("capacity > 0", name="capacity_positive"),
        Index("ix_events_course_id_start_at", "course_id", "start_at"),
    )

    id: Mapped[uuid.UUID] = mapped_column(primary_key=True, server_default=text("uuidv7()"))  # PG18; else default=uuid7 in app
    course_id: Mapped[uuid.UUID] = mapped_column(ForeignKey("courses.id", ondelete="CASCADE"), index=True)
    title: Mapped[str] = mapped_column(String(200))
    start_at: Mapped[datetime]
    end_at: Mapped[datetime]
    capacity: Mapped[int]
    seats_taken: Mapped[int] = mapped_column(server_default=text("0"))
    deleted_at: Mapped[datetime | None]
    version: Mapped[int] = mapped_column(server_default=text("1"))

    course: Mapped["Course"] = relationship(back_populates="events", lazy="raise")
    __mapper_args__ = {"version_id_col": version}

class Enrollment(TimestampMixin, Base):
    __tablename__ = "enrollments"
    __table_args__ = (UniqueConstraint("event_id", "user_id", name="uq_enrollments_event_user"),)
    id: Mapped[int] = mapped_column(BigInteger, Identity(always=True), primary_key=True)
    event_id: Mapped[uuid.UUID] = mapped_column(ForeignKey("events.id", ondelete="CASCADE"), index=True)
    user_id: Mapped[uuid.UUID] = mapped_column(ForeignKey("users.id", ondelete="RESTRICT"), index=True)
```

Partial unique index for soft delete:
```python
Index("uq_users_email_active", func.lower(User.email), unique=True, postgresql_where=User.deleted_at.is_(None))
```

## Eager loading (no N+1)

```python
stmt = (select(Course)
        .where(Course.trainer_id == user.id, Course.deleted_at.is_(None))
        .options(selectinload(Course.events))
        .order_by(Course.created_at.desc(), Course.id.desc())
        .limit(params.limit).offset(params.offset))
courses = (await session.scalars(stmt)).all()
```

## Atomic seat booking (no race)

```python
async with session.begin():
    result = await session.execute(
        update(Event)
        .where(Event.id == event_id, Event.seats_taken < Event.capacity)
        .values(seats_taken=Event.seats_taken + 1)
    )
    if result.rowcount == 0:
        raise Conflict("Event is full", "event_full")
    session.add(Enrollment(event_id=event_id, user_id=user.id))   # UNIQUE stops double enrollment
```

## Pessimistic lock

```python
async with session.begin():
    wallet = (await session.execute(select(Wallet).where(Wallet.user_id == uid).with_for_update())).scalar_one()
    wallet.balance -= amount
```

## Integrity error -> 409

```python
from sqlalchemy.exc import IntegrityError
try:
    async with session.begin():
        session.add(enrollment)
except IntegrityError as e:
    if "uq_enrollments_event_user" in str(e.orig):
        raise Conflict("Already enrolled", "already_enrolled") from e
    raise
```

## Alembic: concurrent index and safe NOT NULL

```python
def upgrade() -> None:
    op.execute("SET lock_timeout = '5s'")
    op.add_column("courses", sa.Column("level", sa.Text(), nullable=True))
    with op.get_context().autocommit_block():
        op.create_index("ix_courses_level", "courses", ["level"], postgresql_concurrently=True)

# later migration, after backfill:
def upgrade() -> None:
    op.execute("ALTER TABLE courses ADD CONSTRAINT ck_courses_level_nn CHECK (level IS NOT NULL) NOT VALID")
    op.execute("ALTER TABLE courses VALIDATE CONSTRAINT ck_courses_level_nn")
    op.alter_column("courses", "level", nullable=False)
    op.drop_constraint("ck_courses_level_nn", "courses")
```

## Backup and restore drill

```bash
pg_dump -Fc -h db -U backup_user -d app -f app_$(date +%F).dump
createdb -h db -U owner app_restore_test
pg_restore -h db -U owner -d app_restore_test --no-owner app_2026-01-01.dump
psql -h db -U owner -d app_restore_test -c "select count(*) from users;"   # compare with production counts
```
