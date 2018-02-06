## table of todo list

### todo_list

Definition : utf8mb4

| colum name | definition | null | key | remarks |
|:-----------|:------------|:------|:----:|:-------------|
|id|int(10) unsigned|not null|pri|auto_increment|
|title|varchar(30)|not null|uni||
|created|date|not null|||

## table of todo task

### todo_task

Definition : utf8mb4

| colum name | definition | null | key | remarks |
|:-----------|:------------|:------|:----:|:-----------------|
|id|int(10) unsigned|not null|pri|auto_increment|
|title|varchar(30)|not null|uni||
|status|varchar(1)|not null|||
|created|timestamp|not null|||
|updated|timestamp|not null|||
|limit_date|date|not null|||

## table of relationship of list and task

### relation_list_task

Definition : utf8mb4

| colum name | definition | null | key | remarks |
|:-----------|:------------|:------|:----:|:-----------------|
|id|int(10) unsigned|not null|pri|auto_increment|
|list_id|varchar(30)|not null|||
|task_id|varchar(1)|not null|||

