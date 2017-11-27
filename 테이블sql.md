# table name
### user
### chatroom
### match
### category
### restaurant
### foodmenu
### checkyet
  
# attribute  
### user
* email varchar(30) primary key
* pw varchar(20) not null
* nick varchar(10) not null unique
* score float(2,1)
* recommend (보류)
  
### chatroom
* user_id not null
* match_id not null
* content (보류)
* foreign key ('user_id') references user(email)
* foreign key ('match_id') references match(id)
### match
* id int auto_increment primary key
* timeslot date
* max_people int
* create_time date not null
* create_user not null
* memo varchar(50)
* category_id
* foreign key ('category_id') references category(id)


### category
* id
* food_category
* restaurant_id

### restaurant
* id
* location
* name
* business_hour
* score

### foodmenu
* restaurant_id
* menu
* cost

### checkyet
* id
* user_id
* create_time
* recommend
* restaurant_name
* food_category
* location
* menu
* cost
* business_hour