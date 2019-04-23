## tables:
### personas
* id (auto increment)
* group_name
* persona_class
* data (persona class to json string)
* used (Boolean default false)

create command in MYSQL:- <br\>
create table persona(
   id INT NOT NULL AUTO_INCREMENT,
   group_name VARCHAR(100) NOT NULL,
   persona_class VARCHAR(40) NOT NULL,
   data text NOT NULL, 
   used boolean default 0 ,
   PRIMARY KEY ( id )
);



### scenarios
* id (auto increment)
* tc_no
* group_name
* data (Scenario class to json string)

create command in MYSQL:-<br\>
create table scenarios(
id INT NOT NULL AUTO_INCREMENT ,
tc_no VARCHAR(100) NOT NULL,
group_name VARCHAR(100) NOT NULL,
data text NOT NULL,
PRIMARY KEY ( id )
);

### scenario_tags
* id (auto increment)
* scenario_id
* tag (SMOKE, HAPPYPATH, NEGATIVE)
