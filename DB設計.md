## list

### TODO LIST

| colum name | definition | null | key | remarks |
|:-----------|:------------|:------|:----:|:-------------|
|id|int(10) unsigned|not null|pri|auto_increment|
|title|varchar(30)|not null|uni||
|created|date|not null|||


## task

### TODO TASK

| colum name | definition | null | key | remarks |
|:-----------|:------------|:------|:----:|:-----------------|
|id|int(10) unsigned|not null|pri|auto_increment|
|title|varchar(30)|not null|uni||
|status|varchar(1)|not null|||
|created|date|not null|||
|limit_date|date|nullable|||
