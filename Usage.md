##Prerequisite
```ruby
# Require gem for use it
require 'API42'

# Initialize the client with your api token or with the API_42_KEY environment variable
client = API42::Client.new YOUR_API_TOKEN
```

##Resources

####Cursus

```ruby
# Get all cursus
client.cursus

# Get one cursus
client.cursus CURSUS_ID

# Get resource for a given cursus
client.cursus(CURSUS_ID, resource: RESOURCE_NAME)
```

Resources available for a cursus:
- 'locations'
- 'projects'
- 'topics'
- 'users'


####Groups

```ruby
# Get all groups
client.groups

# Get one group
client.groups GROUP_ID
```

####Projects

```ruby
# Get one project
client.projects PROJECT_SLUG

# Get a resource for a given cursus
clients.projects(PROJECT_SLUG, resource: RESOURCE_NAME)
```
Resources available for a cursus:
- 'projects'
- 'users'
- 'team'
- 'scale_teams'

**Warning:** For the 'scale_teams' resource, you need to provide the PROJECT_ID instead of the PROJECT_SLUG.

####Team

```ruby
# Get one team
client.team TEAM_ID
```

####Users

```ruby
# Get one user
client.user USER_LOGIN

# Get resource for a given user
client.user(USER_LOGIN, resource: RESOURCE_NAME)
```

For now, only one resource type is available:
- 'scale_teams'

####Topic

```ruby
# Get one topic
client.topic TOPIC_ID
```

####Scale team

```ruby
# Get one scale team
client.scale_team SCALE_TEAM_ID
```