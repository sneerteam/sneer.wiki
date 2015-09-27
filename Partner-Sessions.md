The PartnerSession API lets you create interactive apps such as games and other shared experiences.

Suppose you want to implement a game of chess. Each game will be a "session" within a Sneer conversation. A session is a sequence of app-specific messages exchanged between you and a partner. In the chess app, for example, each message will be a chess move.

###Session Type
Add the following to your Chess activity:
```
<meta-data
	android:name="sneer:session-type"
	android:value="chess"/>
```

###Joining the Session
```
session = PartnerSession.join(this, new PartnerSession.Listener() {
	@Override
	public void onMessage(Message message) {
		//Called for every message sent by you and by your partner.
	}

	@Override
	public void onUpToDate() {
		//Called when there are no more messages pending in the session.
	}
});
```
PartnerSession.join returns a PartnerSession. In the example above, we kept it in a session field.

###Sending Messages
```
session.send(object);
```
You can send objects and collections such as Strings, Integers, arrays, Maps, Lists or combinations thereof.

###Handling Messages
```
message.wasSentByMe() // Returns true if you sent this message, false if your partner sent it.
message.payload() // Returns the object that was sent.
```

###Example
The [Lizard Spock example app](https://github.com/felipebueno/lizardspock) is implemented in a single Activity class using the API above.