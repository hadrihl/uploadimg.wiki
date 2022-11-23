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

### Add `enctype="multipart/form-data"` in your form

This is part of `form` attribute. 

```html
<form class="form-group" action="/update-store?store_id=${store.id}" method="post" modelAttribute="store" enctype="multipart/form-data">
      <input type="hidden" name="${_csrf.parameterName}"
				value="${_csrf.token}" />
				
      	<div class="mb-3">
      		<label class="form-label">Store ID: </label>
      		<input class="form-control" name="store_id" value="${store.id}" aria-label="Store ID" readonly="true" />
      	</div>
      ...
```

### set file size limit in `application.properties`

```config
spring.servlet.multipart.max-file-size = 15MB
spring.servlet.multipart.max-request-size = 15MB
```