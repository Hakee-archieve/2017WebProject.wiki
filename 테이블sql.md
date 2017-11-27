# table name
### user
### chatroom
### matching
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
* user_id
* match_id
* content (보류)
* foreign key ('user_id') references user(email)
* foreign key ('match_id') references matching(id)
  
### matching
* id int auto_increment primary key
* timeslot date 
* max_people int
* create_time date not null
* create_user not null
* memo varchar(50)
* category_id
* foreign key ('category_id') references category(id)

### category
* id int auto_increment primary key
* food_category varchar(10) not null unique
* restaurant_id
* foreign key ('restaurant_id') references restaurant(id)

### restaurant
* id int auto_increment primary key
* location(보류)
* name varchar(50) not null unique
* business_hour varchar(50)
* score float(2, 1)

### foodmenu
* restaurant_id
* menu varchar(20)
* cost int
* foreign key ('restaurant_id') references restaurant('id')

### checkyet
* id int auto_increment primary key
* user_id
* create_time date not null
* recommend (보류)
* restaurant_name varchar(50) not null unique
* food_category varchar(10) not null unique
* location (보류)
* menu varchar(20)
* cost int
* business_hour varchar(50)
* foreign key ('user_id') references user('email')

