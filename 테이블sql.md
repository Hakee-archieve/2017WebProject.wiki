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
* email varchar(50) primary key
* pw varchar(20)
* nick varchar(10)
* score float(2,1)
* recommend
  
### chatroom
* user_id
* match_id
* content
  
### match
* id
* timeslot
* max_people
* create_time
* create_user
* memo
* category_id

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