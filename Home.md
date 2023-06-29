## Sockets:

* ipc:///tmp/drop_shot/state - PUB - Publishing objects pos and vel
* ipc:///tmp/drop_shot/control - REP - Adding, Removing objects

### Pub message:
* time;obj1_id,posX,posY,posZ,velX,velY,velZ;obj2_id,....

### Control:

* "s" - stop, exit process

* "a:mass,CS,posX,posY,posZ,velX,velY,velZ" or "a:mass,CS,posX,posY,posZ"  - add obj with passed params

* "r:obj_id" - remove obj with passed id

* "w:obj1_id,windX,windY,windZ;obj2_id,..." - wind update




