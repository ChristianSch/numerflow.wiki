# Requests
(uses the python module `requests`)

## LOGIN
```
requests.post('https://api.numer.ai/login',
                          data={'email': username,
                                'password': userpass})
```
returns:

```
{'username': 'someusername',
'refreshToken': 'XXXXXXXXXXXXXXXXXXXXXXXX',
'id': 'XXXXXXXXXXXXXXXXXXXXXXXX',
'accessToken': 'XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX.XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX.XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX'}
```

## Fetch the competitions
```
requests.get('https://api.numer.ai/competitions?{%22leaderboard%22:%22current%22,%22end_date%22:{%22$gt%22:%222016-08-24T18:06:43.474Z%22}}').json()
```

the query params are build by the following js code:
```
"/competitions?" + JSON.stringify({
    end_date: {
        $gt: new Date(Date.now() - 55296e5)
    },
    leaderboard: "best25"
}
```
the data returned is quite verbose and includes the current and upcoming round at the time I checked:

upcoming round:
```
{"end_date": "2016-09-01T00:00:00.000Z", "title": "Round 16", "dataset_id": "57bd1a0c95c9fe518ccf18a8", "_id": "57bd19cb95c9fe518ccf18a7", "start_date": "2016-08-25T00:00:00.000Z", "leaderboard": []}
```

current round:
```
{"end_date": "2016-08-25T00:00:00.000Z", "title": "Round 15", "dataset_id": "57b4899195c9fe518ccf18a6", "_id": "57b4895595c9fe518ccf18a5", "start_date": "2016-08-18T00:00:00.000Z", "leaderboard": [{"username": "wsw", "originality": {"public": 0}, "earned": 6868.460000000002, "created": "2016-08-18T21:35:28.952Z", "rank": {"public": 1}, "logloss": {"public": {"current": "0.64714", "best": "0.64390"}}, "earnings": {"public": 738.4069145590257}}, {"username": "xirax", "originality": {"public": 0}, "earned": 8197.57, "created": "2016-08-23T15:11:16.460Z", "rank": {"public": 2}, "logloss": {"public": {"current": "0.66387", "best": "0.65538"}}, "earnings": {"public": 281.65942964506223}}, …]}
```