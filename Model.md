* > rails d  model Reminder
* > rails generate model Reminder sent_at:datetime event:references
* > bundle exec rails db:migrate
* > bundle exec rails db:migrate


***
* > Error constraint "fk_rails_3793fddbe7" cannot be implemented DETAIL: Key columns "event_id" and "id" are of incompatible types: bigint and uuid.
  * > Add ,type: :uuid. in the migration file --> foreign_key: true, _**type: :uuid**_
* >change Id from type Integer to type uuid
  * > create_table :reminders,  _**id: :uuid**_ do |t|