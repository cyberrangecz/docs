The following tables display the actions that can perform the users with the specified role. To be specific it displays all endpoints available across CyberRangeCZ Platform microservices that can be called. Because of that tables are divided based on individual microservices and then divided based on the resource to which they relate. The more detailed description of the endpoints are in the pages in this section.


### User and Group Microservice

!!! note
    Every user holds the default role ``ROLE_USER_AND_GROUP_TRAINEE``, so the Trainee column applies to power users and administrators as well.

#### Users Endpoints

!!! note
    The symbols:
    &nbsp; &nbsp; &nbsp; &nbsp; :material-hexagram:{: .green } means that a trainee can retrieve only their own account.
    &nbsp; &nbsp; &nbsp; &nbsp; :material-cards-spade:{: .green } means that a trainee gets anonymized data of other users.

| Action | CRUD operation | Trainee | Power User | Administrator |
| ------ | :------------: | :-----: | :--------: | :-----------: |
| Import users | CREATE | :material-close-thick:{: .icon .red } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Get users | READ | :material-close-thick:{: .icon .red } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Get users In groups | READ | :material-close-thick:{: .icon .red } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Get user | READ | :material-check-bold:{: .icon .green } :material-hexagram:{: .green } | :material-check-bold:{: .icon .green } | :material-check-bold:{: .icon .green } |
| Get all users not in given group | READ | :material-close-thick:{: .icon .red } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Get roles of user | READ | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } | :material-check-bold:{: .icon .green } |
| Get user info | READ | :material-check-bold:{: .icon .green } | :material-check-bold:{: .icon .green } | :material-check-bold:{: .icon .green } |
| Get users with given IDs | READ | :material-check-bold:{: .icon .green } :material-cards-spade:{: .green } | :material-check-bold:{: .icon .green } | :material-check-bold:{: .icon .green } |
| Get initial OIDC users | READ | :material-close-thick:{: .icon .red } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Delete user | DELETE | :material-close-thick:{: .icon .red } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Delete users | DELETE | :material-close-thick:{: .icon .red } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |

#### Groups Endpoints
| Action | CRUD operation | Trainee | Power User | Administrator |
| ------ | :------------: | :-----: | :--------: | :-----------: |
| Create new group | CREATE | :material-close-thick:{: .icon .red } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Get groups | READ | :material-close-thick:{: .icon .red } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Get group | READ | :material-close-thick:{: .icon .red } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Get roles of group | READ | :material-close-thick:{: .icon .red } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Update group | UPDATE | :material-close-thick:{: .icon .red } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Remove users | UPDATE | :material-close-thick:{: .icon .red } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Assign role to group | UPDATE | :material-close-thick:{: .icon .red } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Remove role from group | UPDATE | :material-close-thick:{: .icon .red } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Add users | UPDATE | :material-close-thick:{: .icon .red } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Delete group | DELETE | :material-close-thick:{: .icon .red } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Delete groups | DELETE | :material-close-thick:{: .icon .red } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |

#### Roles Endpoints
| Action | CRUD operation | Trainee | Power User | Administrator |
| ------ | :------------: | :-----: | :--------: | :-----------: |
| Get roles | READ | :material-close-thick:{: .icon .red } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Get role | READ | :material-close-thick:{: .icon .red } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Get roles not in given group | READ | :material-close-thick:{: .icon .red } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Get users with given role | READ | :material-close-thick:{: .icon .red } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Get users with given role type | READ | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } | :material-check-bold:{: .icon .green } |
| Get users with given role type and not with given IDs | READ | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } | :material-check-bold:{: .icon .green } |

#### Microservices Endpoints
| Action | CRUD operation | Trainee | Power User | Administrator |
| ------ | :------------: | :-----: | :--------: | :-----------: |
| Get Microservices | READ | :material-close-thick:{: .icon .red } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Register New Microservice | CREATE/UPDATE | :material-check-bold:{: .icon .green } | :material-check-bold:{: .icon .green } | :material-check-bold:{: .icon .green } |

!!! warning
    Registration of a microservice is not secured at all. The ingress does not route registration requests (``POST /microservices``), so only services inside the cluster can register.

### Training Microservice

#### Training Definitions Endpoints

!!! note
    The symbols:
    &nbsp; &nbsp; &nbsp; &nbsp; :material-hexagram:{: .green } means that action can be performed only by an author of that particular training definition.
    &nbsp; &nbsp; &nbsp; &nbsp; :material-cards-spade:{: .green } means that action can be performed only by a participant (a trainee or an organizer) of a training instance created from that training definition.

    Organizers and designers who are not its authors cannot access an unreleased training definition.

| Action | CRUD operation | Trainee | Organizer | Designer | Administrator |
| ------ | :------------: | :-----: | :-------: | :------: | :-----------: |
| Create training definition with its levels | CREATE | :material-close-thick:{: .icon .red } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } | :material-check-bold:{: .icon .green } |
| Clone training definition | CREATE | :material-close-thick:{: .icon .red } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } :material-hexagram:{: .green } | :material-check-bold:{: .icon .green } |
| Upload attachment | CREATE | :material-close-thick:{: .icon .red } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } :material-hexagram:{: .green } | :material-check-bold:{: .icon .green } |
| Link stored attachment | CREATE | :material-close-thick:{: .icon .red } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } :material-hexagram:{: .green } | :material-check-bold:{: .icon .green } |
| Find training definition by ID | READ | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } :material-cards-spade:{: .green } | :material-check-bold:{: .icon .green } :material-hexagram:{: .green } | :material-check-bold:{: .icon .green } |
| Find all training definitions | READ | :material-close-thick:{: .icon .red } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } | :material-check-bold:{: .icon .green } |
| Find all training definitions for organizers | READ | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Find level by ID | READ | :material-close-thick:{: .icon .red } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } | :material-check-bold:{: .icon .green } |
| Get designers not in given training definition | READ | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } | :material-check-bold:{: .icon .green } | :material-check-bold:{: .icon .green } |
| Get authors | READ | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } | :material-check-bold:{: .icon .green } | :material-check-bold:{: .icon .green } |
| Get MITRE techniques of played training definitions | READ | :material-check-bold:{: .icon .green } | :material-close-thick:{: .icon .red } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| List attachments | READ | :material-check-bold:{: .icon .green } :material-cards-spade:{: .green } | :material-check-bold:{: .icon .green } | :material-check-bold:{: .icon .green } | :material-check-bold:{: .icon .green } |
| Download attachment | READ | :material-check-bold:{: .icon .green } :material-cards-spade:{: .green } | :material-check-bold:{: .icon .green } | :material-check-bold:{: .icon .green } | :material-check-bold:{: .icon .green } |
| Download attachment poster | READ | :material-check-bold:{: .icon .green } :material-cards-spade:{: .green } | :material-check-bold:{: .icon .green } | :material-check-bold:{: .icon .green } | :material-check-bold:{: .icon .green } |
| Get attachment metadata (HEAD) | READ | :material-check-bold:{: .icon .green } :material-cards-spade:{: .green } | :material-check-bold:{: .icon .green } | :material-check-bold:{: .icon .green } | :material-check-bold:{: .icon .green } |
| Update training definition and its levels | UPDATE | :material-close-thick:{: .icon .red } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } :material-hexagram:{: .green } | :material-check-bold:{: .icon .green } |
| Edit authors | UPDATE | :material-close-thick:{: .icon .red } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } :material-hexagram:{: .green } | :material-check-bold:{: .icon .green } |
| Switch state | UPDATE | :material-close-thick:{: .icon .red } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } :material-hexagram:{: .green } | :material-check-bold:{: .icon .green } |
| Delete training definition | DELETE | :material-close-thick:{: .icon .red } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } :material-hexagram:{: .green } | :material-check-bold:{: .icon .green } |


#### Training Instances Endpoints

!!! note
    The symbols:
    &nbsp; &nbsp; &nbsp; &nbsp; :material-hexagram:{: .green } means that action can be performed only by the organizer of that particular training instance.
    &nbsp; &nbsp; &nbsp; &nbsp; :material-cards-spade:{: .green } means that action can be performed only by a trainee who takes part in that particular training instance.

| Action | CRUD operation | Trainee | Organizer | Designer | Administrator |
| ------ | :------------: | :-----: | :-------: | :------: | :-----------: |
| Create training instance | CREATE | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Find training instance by ID | READ | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } :material-hexagram:{: .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Find all training instances | READ | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Find access token of training instance by pool ID | READ | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Find all training runs by training instance ID | READ | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } :material-hexagram:{: .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Get organizers of training instance | READ | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } :material-hexagram:{: .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Get organizers not in given training instance | READ | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } :material-hexagram:{: .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Get events of training instance | READ | :material-check-bold:{: .icon .green } :material-cards-spade:{: .green } | :material-check-bold:{: .icon .green } :material-hexagram:{: .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Update training instance | UPDATE | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } :material-hexagram:{: .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Assign pool | UPDATE | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } :material-hexagram:{: .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Unassign pool | UPDATE | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } :material-hexagram:{: .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Edit organizers | UPDATE | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } :material-hexagram:{: .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Delete training instance | DELETE | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } :material-hexagram:{: .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |

#### Training Runs Endpoints

!!! note
    The symbols:
    &nbsp; &nbsp; &nbsp; &nbsp; :material-hexagram:{: .green } means that action can be performed only by the trainee of that particular training run.
    &nbsp; &nbsp; &nbsp; &nbsp; :material-cards-spade:{: .green } means that action can be performed only by the organizer of that particular training run.

| Action | CRUD operation | Trainee | Organizer | Designer | Administrator |
| ------ | :------------: | :-----: | :-------: | :------: | :-----------: |
| Access training run | CREATE | :material-check-bold:{: .icon .green } | :material-close-thick:{: .icon .red } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Is correct answer | CREATE | :material-check-bold:{: .icon .green } :material-hexagram:{: .green } | :material-close-thick:{: .icon .red } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Is correct passkey | CREATE | :material-check-bold:{: .icon .green } :material-hexagram:{: .green } | :material-close-thick:{: .icon .red } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Request cleanup of own sandbox (by sandbox ID) | CREATE | :material-check-bold:{: .icon .green } | :material-close-thick:{: .icon .red } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Request cleanup of own sandbox (by allocation unit ID) | CREATE | :material-check-bold:{: .icon .green } | :material-close-thick:{: .icon .red } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Find training run by ID | READ | :material-check-bold:{: .icon .green } :material-hexagram:{: .green } | :material-close-thick:{: .icon .red } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Get all accessed training runs | READ | :material-check-bold:{: .icon .green } | :material-close-thick:{: .icon .red } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Get own active sandboxes | READ | :material-check-bold:{: .icon .green } | :material-close-thick:{: .icon .red } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Get next level | READ | :material-check-bold:{: .icon .green } :material-hexagram:{: .green } | :material-close-thick:{: .icon .red } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Get visited level | READ | :material-check-bold:{: .icon .green } :material-hexagram:{: .green } | :material-close-thick:{: .icon .red } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Get correct answers of training run | READ | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } :material-cards-spade:{: .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Get solution | READ | :material-check-bold:{: .icon .green } :material-hexagram:{: .green } | :material-close-thick:{: .icon .red } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Get hint | READ | :material-check-bold:{: .icon .green } :material-hexagram:{: .green } | :material-close-thick:{: .icon .red } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Resume training run | READ | :material-check-bold:{: .icon .green } :material-hexagram:{: .green } | :material-close-thick:{: .icon .red } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Get participant | READ | :material-check-bold:{: .icon .green } :material-hexagram:{: .green } | :material-close-thick:{: .icon .red } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Get users by IDs (only users who share a training instance with the caller) | READ | :material-check-bold:{: .icon .green } | :material-check-bold:{: .icon .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Finish training run | UPDATE | :material-check-bold:{: .icon .green } :material-hexagram:{: .green } | :material-close-thick:{: .icon .red } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Evaluate responses to assessment | UPDATE | :material-check-bold:{: .icon .green } :material-hexagram:{: .green } | :material-close-thick:{: .icon .red } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Delete training runs | DELETE | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Delete training run | DELETE | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } :material-cards-spade:{: .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |

#### Export & Import Endpoints

!!! note
    The symbols:
    &nbsp; &nbsp; &nbsp; &nbsp; :material-hexagram:{: .green } means that action can be performed only by an author of that particular training definition.
    &nbsp; &nbsp; &nbsp; &nbsp; :material-cards-spade:{: .green } means that action can be performed only by the organizer of that particular training instance.

| Action | CRUD operation | Trainee | Organizer | Designer | Administrator |
| ------ | :------------: | :-----: | :-------: | :------: | :-----------: |
| Import training definition | CREATE | :material-close-thick:{: .icon .red } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } | :material-check-bold:{: .icon .green } |
| Get exported training definition and levels | READ | :material-close-thick:{: .icon .red } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } :material-hexagram:{: .green } | :material-check-bold:{: .icon .green } |
| Export training instance | READ | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } :material-cards-spade:{: .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Export scores of training instance | READ | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } :material-cards-spade:{: .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |

#### Cheating Detection Endpoints

!!! note
    The symbol :material-hexagram:{: .green } means that action can be performed only by the organizer of the training instance that the cheating detection belongs to.

| Action | CRUD operation | Trainee | Organizer | Designer | Administrator |
| ------ | :------------: | :-----: | :-------: | :------: | :-----------: |
| Create and run cheating detection | CREATE | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } :material-hexagram:{: .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Get cheating detections of training instance | READ | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } :material-hexagram:{: .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Get detection events and their details | READ | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } :material-hexagram:{: .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Export cheating detection results | READ | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } :material-hexagram:{: .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Rerun cheating detection | UPDATE | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } :material-hexagram:{: .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Delete cheating detection | DELETE | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } :material-hexagram:{: .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |

### Sandbox Microservice

!!! note
    The symbols:
    &nbsp; &nbsp; &nbsp; &nbsp; :material-hexagram:{: .green } means that a trainee can perform the action only on a sandbox allocation unit they allocated themselves.
    &nbsp; &nbsp; &nbsp; &nbsp; :material-cards-spade:{: .green } means that a trainee can perform the action only with a valid training access token of the training instance that holds the pool.

#### Pools Endpoints

| Action | CRUD operation | Trainee | Organizer | Designer | Administrator |
| ------ | :------------: | :-----: | :-------: | :------: | :-----------: |
| Create new pool | CREATE | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Create sandbox allocation units | CREATE | :material-check-bold:{: .icon .green } :material-cards-spade:{: .green } | :material-check-bold:{: .icon .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Lock given pool | CREATE | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Create cleanup requests | CREATE | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Create cleanup requests for failed sandboxes | CREATE | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Create cleanup requests for unlocked sandboxes | CREATE | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Get a list of pools | READ | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Retrieve a pool | READ | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Retrieve the definition associated with a pool | READ | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Get a list of Sandbox Allocation Units | READ | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| List locks for given pool | READ | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Get lock of the given pool | READ | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| List Allocation Request for this pool | READ | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| List Cleanup Request for this pool | READ | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Get a list of sandboxes in given pool | READ | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Get unlocked sandbox in given pool and lock it (a valid training access token is required for every role) | READ | :material-check-bold:{: .icon .green } :material-cards-spade:{: .green } | :material-check-bold:{: .icon .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Generate management SSH config for given pool | READ | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Get variable names of the pool's definition | READ | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Get role grants of given pool | READ | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Update pool | UPDATE | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Set role grants of given pool | UPDATE | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Cancel all allocations in given pool | UPDATE | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Delete given lock | DELETE | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Delete pool | DELETE | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |


#### Cleanup Requests Endpoints
| Action | CRUD operation | Trainee | Organizer | Designer | Administrator |
| ------ | :------------: | :-----: | :-------: | :------: | :-----------: |
| Retrieve a Sandbox Cleanup Request | READ | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Retrieve a terraform Cleanup stage | READ | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Retrieve a Sandbox Networking Cleanup stage | READ | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Retrieve a Sandbox Provisioning Cleanup stage | READ | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Retrieve outputs of a Cleanup stage | READ | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Cancel given Cleanup Request | UPDATE | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |


#### Cloud Endpoints
| Action | CRUD operation | Trainee | Organizer | Designer | Administrator |
| ------ | :------------: | :-----: | :-------: | :------: | :-----------: |
| Get list of images | READ | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } | :material-check-bold:{: .icon .green } | :material-check-bold:{: .icon .green } |
| Get list of flavors | READ | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } | :material-check-bold:{: .icon .green } | :material-check-bold:{: .icon .green } |
| Get the quota set and name of project | READ | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Get absolute limits of project | READ | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |


#### Definitions Endpoints
| Action | CRUD operation | Trainee | Organizer | Designer | Administrator |
| ------ | :------------: | :-----: | :-------: | :------: | :-----------: |
| Create a new sandbox definition | CREATE | :material-close-thick:{: .icon .red } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } | :material-check-bold:{: .icon .green } |
| Generate variables for local sandboxes | CREATE | :material-close-thick:{: .icon .red } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } | :material-check-bold:{: .icon .green } |
| Retrieve the definition | READ | :material-check-bold:{: .icon .green } | :material-check-bold:{: .icon .green } | :material-check-bold:{: .icon .green } | :material-check-bold:{: .icon .green } |
| Retrieve a list of sandbox definitions | READ | :material-check-bold:{: .icon .green } | :material-check-bold:{: .icon .green } | :material-check-bold:{: .icon .green } | :material-check-bold:{: .icon .green } |
| Retrieve a list of definition refs (branches and tags) | READ | :material-check-bold:{: .icon .green } | :material-check-bold:{: .icon .green } | :material-check-bold:{: .icon .green } | :material-check-bold:{: .icon .green } |
| Retrieve the topology of the definition | READ | :material-check-bold:{: .icon .green } | :material-check-bold:{: .icon .green } | :material-check-bold:{: .icon .green } | :material-check-bold:{: .icon .green } |
| Get variable names of the definition | READ | :material-check-bold:{: .icon .green } | :material-check-bold:{: .icon .green } | :material-check-bold:{: .icon .green } | :material-check-bold:{: .icon .green } |
| Get roles declared by the definition | READ | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } | :material-check-bold:{: .icon .green } | :material-check-bold:{: .icon .green } |
| Delete the definition | DELETE | :material-close-thick:{: .icon .red } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } | :material-check-bold:{: .icon .green } |


#### Allocation Requests Endpoints
| Action | CRUD operation | Trainee | Organizer | Designer | Administrator |
| ------ | :------------: | :-----: | :-------: | :------: | :-----------: |
| Retrieve a Sandbox Allocation Request | READ | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Retrieve a terraform Allocation stage | READ | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Retrieve a Sandbox Networking Allocation stage | READ | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Retrieve a Sandbox Provisioning Allocation stage | READ | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Retrieve outputs of an Allocation stage | READ | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Cancel given Allocation Request | UPDATE | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |


#### Sandbox Allocation Units Endpoints
| Action | CRUD operation | Trainee | Organizer | Designer | Administrator |
| ------ | :------------: | :-----: | :-------: | :------: | :-----------: |
| Create cleanup request | CREATE | :material-check-bold:{: .icon .green } :material-hexagram:{: .green } | :material-check-bold:{: .icon .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Lock given allocation unit | CREATE | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| List allocation units by their creator | READ | :material-check-bold:{: .icon .green } :material-hexagram:{: .green } | :material-check-bold:{: .icon .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Retrieve a Sandbox Allocation Unit | READ | :material-check-bold:{: .icon .green } :material-hexagram:{: .green } | :material-check-bold:{: .icon .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Retrieve a Sandbox Cleanup Request for an Allocation Unit | READ | :material-check-bold:{: .icon .green } :material-hexagram:{: .green } | :material-check-bold:{: .icon .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Retrieve a Sandbox Allocation Request for an Allocation Unit | READ | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Get lock of given allocation unit | READ | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Update a Sandbox Allocation Unit | UPDATE | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Restart failed allocation stages | UPDATE | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Delete cleanup request | DELETE | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Unlock given allocation unit | DELETE | :material-check-bold:{: .icon .green } :material-hexagram:{: .green } | :material-check-bold:{: .icon .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |

#### Sandboxes Endpoints
| Action | CRUD operation | Trainee | Organizer | Designer | Administrator |
| ------ | :------------: | :-----: | :-------: | :------: | :-----------: |
| Retrieve a sandbox | READ | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Get topology data for given sandbox | READ | :material-check-bold:{: .icon .green } | :material-check-bold:{: .icon .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Get connection data for a node of the topology | READ | :material-check-bold:{: .icon .green } | :material-check-bold:{: .icon .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Generate SSH config for User access to this sandbox | READ | :material-check-bold:{: .icon .green } | :material-check-bold:{: .icon .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Get Spice consoles urls | READ | :material-check-bold:{: .icon .green } | :material-check-bold:{: .icon .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Get a console for given machine | READ | :material-check-bold:{: .icon .green } | :material-check-bold:{: .icon .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Get MAN out port IP | READ | :material-check-bold:{: .icon .green } | :material-check-bold:{: .icon .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Get VPN configuration for given sandbox | READ | :material-check-bold:{: .icon .green } | :material-check-bold:{: .icon .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Retrieve a VM info | READ | :material-check-bold:{: .icon .green } | :material-check-bold:{: .icon .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |
| Perform specified action on given VM | UPDATE | :material-check-bold:{: .icon .green } | :material-check-bold:{: .icon .green } | :material-close-thick:{: .icon .red } | :material-check-bold:{: .icon .green } |

### Answers Storage

The Answers Storage service does not check roles. It has no ingress, and only other CyberRangeCZ Platform services call it from inside the cluster.
