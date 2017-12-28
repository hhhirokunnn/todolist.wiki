## todo_list

### table of todo list

| colum name | definition | null | key | remarks |
|:-----------|:------------|:------|:----:|:-------------|
|id|int(10) unsigned|not null|pri|auto_increment|
|title|varchar(30)|not null|uni||
|created|date|not null|||

## todo_task

### table of todo task

| colum name | definition | null | key | remarks |
|:-----------|:------------|:------|:----:|:-----------------|
|id|int(10) unsigned|not null|pri|auto_increment|
|title|varchar(30)|not null|uni||
|status|varchar(1)|not null|||
|created|date|not null|||
|limit_date|date|nullable|||

## relation_list_task

### table of relationship of list and task

| colum name | definition | null | key | remarks |
|:-----------|:------------|:------|:----:|:-----------------|
|id|int(10) unsigned|not null|pri|auto_increment|
|list_id|varchar(30)|not null|||
|task_id|varchar(1)|not null|||

