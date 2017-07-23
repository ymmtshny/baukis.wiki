# ユーザー認証

`bin/rails g model StaffMember`

```
invoke  active_record
create    db/migrate/20170723122615_create_staff_members.rb
create    app/models/staff_member.rb
invoke    rspec
create      spec/models/staff_member_spec.rb
```

```
class CreateStaffMembers < ActiveRecord::Migration
  def change
    create_table :staff_members do |t|

      t.string :email, null:false
      t.string :email_for_index, null:false
      t.string :family_name,null:false
      t.string :given_name,null:false
      t.string :family_name_kana,null:false
      t.string :given_name_kana,null:false
      t.string :hashed_password, null:false
      t.date :start_date, null:false
      t.date :end_date
      t.boolean :suspended, null:false, default:false
      t.timestamps
    end
    
    add_index :staff_members, :email_for_index, uniquness:true
    add_index :staff_members, [:family_name_kana, :given_name_kana]
    
  end
end

```
`bin/rake db:migrate`

カラムの確認
```
bin/rails r 'StaffMember.columns.each{|c| p [c.name, c.type]}'
```