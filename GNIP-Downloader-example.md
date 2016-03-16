username: xxx@gmail.com
List of active jobs tied to this account:

curl -sS -v -X GET -uusername "https://historical.gnip.com/accounts/UniversityofRochester/jobs.json" | jq '.'

create a json file with all the rules and filters:
name the file, say file.json

example content of the file can be:
{
	"publisher": "twitter",
	"streamType": "track",
	"dataFormat": "activity-streams",
	"fromDate": "201602050745",
	"toDate": "201602060000",
	"title": "Crane Collapse Feb 2016 filter 4",
	"rules": [{
		"value": "(#cranecollapse) (crane contains:collapse) (lang:en OR twitter_lang:en) country_code:US time_zone:\"Eastern Time (US & Canada)\"",
		"tag": "crane_collapse_filter4"
	}]
}

Once you have the json file with the rules, run the following

curl -v -X POST -u<username> "https://historical.gnip.com/accounts/UniversityofRochester/jobs.json" -d @<file.json>

If everything goes

The gnip api will return a response like this:

{"title":"Crane Collapse Tweets, Feb 5th 2016 NYC","account":"UniversityofRochester","publisher":"twitter","streamType":"track","format":"activity_streams","fromDate":"201602050745","toDate":"201602060000","requestedBy":"henry.kautz@gmail.com","requestedAt":"2016-03-15T21:11:01Z","status":"opened","statusMessage":"Waiting on quote from Gnip.","jobURL":"https://historical.gnip.com:443/accounts/UniversityofRochester/publishers/twitter/historical/track/jobs/9e3qytppra.json"}