Welcome to the uploadimg wiki!

### Create simple `user` table

```sql
create table `user` (
	id int not null auto_increment,
    username varchar(255) not null,
    imageFile varchar(255),
    primary key (id)
);
```

### Update dependency on `pom.xml`

```xml
<dependency>
        	<groupId>commons-io</groupId>
         	<artifactId>commons-io</artifactId>
         	<version>2.6</version>
      	</dependency>
```

