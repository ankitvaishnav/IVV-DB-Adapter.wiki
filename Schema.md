## tables:
### personas
* id (auto increment)
* group_name
* persona_class
* data (persona class to json string)
* used (Boolean default false)
### scenarios
* id (auto increment)
* tc_no
* group_name
* data (Scenario class to json string)

### scenario_tags
* id (auto increment)
* scenario_id
* tag (SMOKE, HAPPYPATH, NEGATIVE)
