```
>>> use App\User
>>> $user = new User;
=> App\User {#xxxx}
>>> $user->name = 'sampleName';
=> "sampleName"
>>> $user->email = 'sample@sample.com';
=> "sample@sample.com"
>>> $user->password = bcrypt('samplePass')
=> "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
>>> $user->save();
=> true
>>> $user;
=> App\User {#xxx
     id: 1,
     name: "sampleName",
     email: "sample@sample.com",
     updated_at: "20XX-05-21 09:00:00",
     created_at: "20XX-05-21 09:00:00",
   }
>>> $user->delete();
=> true

```