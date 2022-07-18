### * ActiveRecord
* Team.has_many(:events ,through: :team_event )
* rails generate model ModelName ColumnOneName:ColumnOneType ColumnTwoName:ColumnTwoType
* Models are singular (tables are plural)
* rails generate model Reminder sent_at:datetime event_id:refrences
* drop table
* t.references :event, null: false, foreign_key: true, type: :uuid


***


1. * > `rails generate model ModelName ColumnOneName:ColumnOneType ColumnTwoName:ColumnTwoType`
      * `rails generate model Refund event:references`
      * `rails generate model Reminder sent_at:datetime event:references`
2. * >change Id from type Integer to type uuid
  * > create_table :reminders,  _**id: :uuid**_ do |t|


***



## Sample Example
```
`class CreateRefunds < ActiveRecord::Migration[7.0]`
  `def change`
    `create_table :refunds ,  id: :uuid do  |t|`
      `t.references :event, null: false, foreign_key: true,type: :uuid`
      `t.timestamps`
    `end`
  `end`
`end`

```
3. * > Last step is to run `bundle exec rails db: migrate`
***
* > Error constraint "fk_rails_3793fddbe7" cannot be implemented DETAIL: Key columns "event_id" and "id" are of incompatible types: bigint and uuid.
  * > Add ,type: :uuid. in the migration file --> foreign_key: true,
  _**type: :uuid**_
***

### [Deleting all records in a database table](https://stackoverflow.com/questions/5322298/deleting-all-records-in-a-database-table)
 * object.delete_all
 * object.count

* **create!** raises an exception while **create** returns the object (unsaved object if it does not pass validations).
* **save!** raises an error while **save** returns true/false.
* save does not take attributes, create does.
* new does not save. new is similar to build in ActiveRecord context. create saves to the database and returns true or false depending on model validations. create! saves to the database but raises an exception if there are errors in model validations (or any other error).> 


***
`   Object.attribute_names
=> ["id", "event_id", "created_at", "updated_at"]`
> `Refund.attribute_names`
> `=> ["id", "event_id", "created_at", "updated_at"]`

***
## enum

Adding an enum to an existing model is as simple as adding an integer column to that table. You can generate a new migration by using the following bash command:
> `
> $ bundle exec rails g migration AddStatusToUsers status:integers
> This will generate the following migration:

> class AddStatusToUsers < ActiveRecord::Migration[6.0]
>   def change
>     add_column :users, :status, :integer, default: 0
>   end
> end
> `

`> Run the migration using bundle exec `rails db: migrate`. In your User model, you need to define the enum as:`


