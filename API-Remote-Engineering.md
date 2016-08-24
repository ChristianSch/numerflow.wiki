# Requests
(uses the python module `requests`)

## LOGIN
```
requests.post('https://api.numer.ai/login',
                          data={'email': username,
                                'password': userpass})
```

-> returns:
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

## Past Submissions
Public:
```
requests.get('https://api.numer.ai/user/rogue').json()
```

-> result:
```
{u'username': u'rogue', u'created': u'2016-06-22T08:01:18.000Z', u'followers': 0, u'earnings': 0, u'_id': u'576a45ce1bf7c40f0063a961', u'submissions': [{u'accuracy_score': u'0.69478', u'_id': u'57bde0a4d996970f0027c7d7', u'metric': u'LOGLOSS', u'created': u'2016-08-24T18:00:04.755Z'}, {u'accuracy_score': u'0.69390', u'_id': u'57a49bd1c5ddad0f004b873f', u'metric': u'LOGLOSS', u'created': u'2016-08-05T13:59:48.696Z'}, {u'accuracy_score': u'0.69227', u'_id': u'5770de688f555e0f00e9c11b', u'metric': u'LOGLOSS', u'created': u'2016-06-27T08:06:02.242Z'}, {u'accuracy_score': u'0.69328', u'_id': u'5770de3b8f555e0f00e9c119', u'metric': u'LOGLOSS', u'created': u'2016-06-27T08:05:17.204Z'}, {u'accuracy_score': u'0.69227', u'_id': u'576aac771bf7c40f0063a994', u'metric': u'LOGLOSS', u'created': u'2016-06-22T15:19:20.842Z'}, {u'accuracy_score': u'0.69851', u'_id': u'576a6a43a5834b0f006de82f', u'metric': u'LOGLOSS', u'created': u'2016-06-22T10:36:53.358Z'}, {u'accuracy_score': u'0.69184', u'_id': u'576a64f30892270f002284f2', u'metric': u'LOGLOSS', u'created': u'2016-06-22T10:14:12.531Z'}], u'badges': []}
```

Private:
```
requests.get('https://api.numer.ai/user/rogue', headers={'Authorization':'Bearer XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX.XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX.XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX'}).json()
```

-> result:
```
{u'username': u'rogue', u'rewards': [{u'start_date': u'2016-08-04T00:00:00.000Z', u'end_date': u'2016-08-11T00:00:00.000Z', u'earned': 0}], u'followed': False, u'created': u'2016-06-22T08:01:18.000Z', u'withdrawals': [], u'notifications': True, u'followers': 0, u'earnings': 0, u'balance': {u'claimed': 0, u'unclaimed': 0, u'withdrawal': 0}, u'_id': u'576a45ce1bf7c40f0063a961', u'submissions': [{u'filename': u'24_08_2016_Bernoulli_NB__a_0_64__bin_0_23.csv', u'accuracy_score': u'0.69478', u'_id': u'57bde0a4d996970f0027c7d7', u'metric': u'LOGLOSS', u'created': u'2016-08-24T18:00:04.755Z'}, {u'filename': u'tpot_nb_alpha_64_bin_0_23.csv', u'accuracy_score': u'0.69390', u'_id': u'57a49bd1c5ddad0f004b873f', u'metric': u'LOGLOSS', u'created': u'2016-08-05T13:59:48.696Z'}, {u'filename': u'predicted_gbc.csv', u'accuracy_score': u'0.69227', u'_id': u'5770de688f555e0f00e9c11b', u'metric': u'LOGLOSS', u'created': u'2016-06-27T08:06:02.242Z'}, {u'filename': u'predicted_rfc_500_0_5.csv', u'accuracy_score': u'0.69328', u'_id': u'5770de3b8f555e0f00e9c119', u'metric': u'LOGLOSS', u'created': u'2016-06-27T08:05:17.204Z'}, {u'filename': u'predicted_gbc.csv', u'accuracy_score': u'0.69227', u'_id': u'576aac771bf7c40f0063a994', u'metric': u'LOGLOSS', u'created': u'2016-06-22T15:19:20.842Z'}, {u'filename': u'predicted_rfc.csv', u'accuracy_score': u'0.69851', u'_id': u'576a6a43a5834b0f006de82f', u'metric': u'LOGLOSS', u'created': u'2016-06-22T10:36:53.358Z'}, {u'filename': u'predicted_gbc.csv', u'accuracy_score': u'0.69184', u'_id': u'576a64f30892270f002284f2', u'metric': u'LOGLOSS', u'created': u'2016-06-22T10:14:12.531Z'}], u'email': u'XXX@XXX.XXX', u'badges': [], u'last_logged_in': u'2016-08-24T18:33:10.742Z'}
```

## Upload
Note: the Amazon S3 part seems to look a lot like this: https://gist.github.com/lukasz-madon/d723e9f4369c54724f62. Not sure where this is from.

1. Authorize Upload
```
res = requests.post('https://api.numer.ai/upload/auth', data={'filename': 'XY', 'mimetype': 'text/csv'}, headers={'Authorization':'Bearer XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX.XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX.XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX'}).json()
```
(probably `text/csv` as mimetype)

-> returns
```
{u'url': u'$AWS_URL', u'signedRequest': u'$SIGNED_REQUEST', u'filename': u'$FILENAME'}
```

2. Upload to AWS bucket. (Not working yet, receiving either `SignatureDoesNotMatch` or `NotImplemented` errors.)
```
with open('/Users/foobar/Documents/Development/numerflow/24_08_2016_Bernoulli_NB__a_0_64__bin_0_23.csv', 'rb') as fp:
    res = requests.put(req['signedRequest'], data=fp, headers={'Referer': 'https://numer.ai', 'Origin':'https://numer.ai', 'x-amz-acl': 'public-read', 'Content-Type': 'text/csv'})
    print res.text
```

3. Submit predictions
```
requests.post('https://api.numer.ai/submissions', data={'competition_id': 'X', 'dataset_id': 'X…X', 'filename': 'foo.csv'})
```

this is how it looks in the js:
```
JSON.stringify({
    competition_id: o._id,
    dataset_id: o.dataset_id,
    filename: i.filename
})
```