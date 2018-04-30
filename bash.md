# Accessing Slack from bash

## Arguments
### Required
<dt>-b</dt>
<dd>The message body</dd>

<dt>-c</dt>
<dd>The channel you are posting to (but see -A below)</dd>

<dt>-t</dt>
<dd>the title of the message you are posting</dd>

<dt>-u</dt>
<dd>The slack hook url to post to (but see -A below)</dd>

### Optional
<dt>-e</dt>
<dd>The slack emoji code to use; if not specified, defaults to :robot_face: because the message will probably be coming from a robot</dd>

<dt>-h</dt>
<dd>This help message.</dd>

<dt>-A</dt>
<dd>Send to the #alerts channel. If this is specified, -c and -u are not required; the emoji is overidden to :scream: and the border color is changed to red because, well, it's an alert!</dd>

<dt>-C</dt>
<dd>The color of the left border of the message, can be formatted as an HTML code; defaults to 'good' which is green.</dd>

<dt>-E</dt>
<dd>Simulate an error by returning exit code 123 - this is useful for testing scripts which call this script.</dd>

<dt>-T</dt>
<dd>Testing mode: the request is not actually sent to Slack, and the JSON which would be sent is output to STDOUT</dd>

<dt>-U</dt>
<dd>The username from whom the message is sent, defaults to the hostname on which the script runs.  Subsequent messages in Slack are indented under this username and ordered chronologically.</dd>

## Examples
### Sending an alert
#### A basic alert
`./postToSlack.sh -A -b "The system drive on server FOO has only 10KB free!" -t "Disk space checker"`
Results in a message that looks similar to this:

![Example alert message](https://github.com/ometecuhtli2001/Slack/blob/master/content/alert%20example.png)

#### A more complete example
This example sends an informational message (as opposed to an alert) and has some basic error handling in case there's a problem with posting the message to Slack.
```bash
#!/bin/bash

# Example for sending a Slack alert and basic error handling if there's a problem sending the alert.

TSTAMP=`date +'%F %R:%S'`

../shared/postToSlack.sh -t "Slack test" -b "$TSTAMP This is a test" -c alerts  -U `hostname` -u "https://hooks.slack.com/services/Txxxxxxxx/Bxxxxxxxx/Exxxxxxxxxxxxxxxxxxxxxxx"
ERRCODE=$?
if [ $ERRCODE -ne 200 ]; then
	echo -e "$TSTAMP\tCall to postToSlack resulted in an error: $ERRCODE"
fi
```
This code yields something like this:
![Informational Slack message](https://github.com/ometecuhtli2001/Slack/blob/master/content/info%20example.png)
