This document is version 1 of our public API. If you think it lacks an important feature, please [open an issue](https://github.com/codingteam/Gestalt/issues/new).

The public API is read-only, so the only HTTP verb supported is `GET`; everything else results in `400 Bad Request`.

Empty fields might be omitted.

# Repos

## URL

`/organizations/codingteam/repos`

## Responses

### `200 OK`

  ```json
[ { "name": "naggum"
  , "stargazers_count": 7
  , "forks_count": 1
  , "description": ".Net-based lisp for a more civilized age"
  , "created_at": "2011-11-03T13:59:46Z"
  , "updated_at": "2016-03-11T08:01:01Z"
  , "pushed_at": "2016-03-17T08:28:56Z"
  , "homepage": "http://naggum.readthedocs.org/"
  , "language": "F#"
  , "open_issues_count": 26
  , "url": "https://github.com/codingteam/naggum"
  , "fork": false
}]
  ```

# News

## URL

`/organizations/codingteam/news`

Optional parameters:

* `since`

  Accepts a date in ISO 8601 format (`YYYY-MM-DDTHH:MM:SSZ`). Only events that occurred on this or later date will be returned.

* `until`

  Accepts a date in ISO 8601 format (`YYYY-MM-DDTHH:MM:SSZ`). Only events that occurred on this or earlier date will be returned.

## Responses

### `200 OK`

Body:

  ```json
[ { "subject": "issue"
  , "action": "assigned|unassigned|labeled|unlabeled|opened|closed|reopened|commented_on"
  , "issue_url": "https://github.com/orgs/codingteam/world-domination/issues/1"
  , "issue_title": "An awful lot of the code is still unwritten"
  , "user": "Minoru"
  , "user_url": "https://github.com/Minoru"
  , "assignee": "ForNeVeR"
  , "assignee_url": "https://github.com/ForNeVeR"
  , "label": "bug|feature etc."
  , "status": "open|closed|reopened"
  , "datetime": "2015-04-17T01:23:45Z"
  }

, { "subject": "pull_request"
  , "action": "assigned|unassigned|labeled|unlabeled|opened|closed|reopened"
  , "pull_request_url": "https://github.com/orgs/codingteam/world-domination/pulls/1"
  , "pull_request_title": "All the Erlang code ever written, in a nice tar.gz.bz2.xz.zip.rar.7z bundle"
  , "user": "Minoru"
  , "user_url": "https://github.com/Minoru"
  , "merged": false
  , "datetime": "2015-04-17T01:23:45Z"
  }

, { "subject": "push"
  , "user": "Minoru"
  , "user_url": "https://github.com/Minoru"
  , "repo": "world-domination"
  , "repo_url": "https://github.com/orgs/codingteam/world-domination"
  , "branch": "develop"
  , "commits_count": "42"
  , "datetime": "2015-04-17T01:23:45Z"
} ]
```

#### Issues

`assignee` and `assignee_url` are only present when `action` is `assigned` or `unassigned`.

`label` is only present when `action` is `labeled` or `unlabeled`.

`status` is only present when `action` is `opened`, `closed` or `reopened`.

#### Pull Requests

`merged` is only present if `action` is `closed`.

### `204 No content`

Body: empty

# Activity

## URL

`/organizations/codingteam/activity`

## Responses

### `200 OK`

For each user and for each repo, provides average number of commits pushed today, in the last 7 days (week) and last 30 days (month). Please note: this means that the commits are counted toward the day they were pushed on, not the day they were commited on.

```json
{ "repos": [ { "name": "world-domination",
               "url": "https://github.com/codingteam/world-domination",
               "day_average": 15,
               "week_average": 1050,
               "month_average": 100500 } ],
  "users": [ { "name": "Minoru", 
               "url": "https://github.com/Minoru",
               "day_average": 15,
               "week_average": 1050,
               "month_average": 100500 } ],
}
```

### `204 No content`

Body: empty

# Analytics

## URL

`/organizations/codingteam/analytics`

## Responses

### `200 OK`

Body:

```json
[ { "user": "Minoru"
  , "user_url": "http://github.com/Minoru"
  , "repos_per_language": {
      "haskell": 1
    , "shell": 1
} } ]
```

### `204 No content`

Body: empty