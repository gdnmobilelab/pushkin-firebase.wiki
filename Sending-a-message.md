There are two different ways to send a message: to a registration (a single user):

    POST /registrations/${REGISTRATION_ID}

or to a topic (many users):

    POST /topics/${TOPIC_ID}

In both cases, the payload sent is the same: a JSON object with a property `message` as an instance of a [Firebase Message](https://firebase.google.com/docs/reference/fcm/rest/v1/projects.messages). You need to use the admin key to send any message.

    import * as fetch from 'node-fetch';

    fetch(`${PUSHKIN_HOST}/topics/TEST_TOPIC`, {
        method: "POST",
        headers: {
            Authorization: ADMIN_KEY,
            "Content-Type: "application/json"
        },
        body: JSON.stringify({
          message: {
              notification: {
                  title: "Test Title",
                  body: "Test body"
              },
              data: {
                whatever: "an extra piece of data"
              }
          }
        })
    });

You will receive a JSON payload with two keys:

- `success`: if `true`, it worked. If `false`, you should also see an `error` object.
- `name`: the Firebase ID of the sent message. It's in the format of a relative URL, like `/projects/project-id/messages/a-long-ID`. Loading that URL doesn't do anything though, so I'm not sure what purpose it serves, aside from being useful for later queries.
