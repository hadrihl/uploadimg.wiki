Welcome to the uploadimg wiki!

### Create simple `user` table

```sql
create table `user` (
    id int not null auto_increment,
    username varchar(255) not null,
    profile_image blob,
    primary key (id)
);
```

