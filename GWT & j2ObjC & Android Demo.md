The crux of the idea is to have the mid-level and high-level code in a Java library with hooks back to the underlying system. The library can be translated in any language, with a Java GWT server in the backend (though a REST server might be better. Hmm....), and the UI, as well as the local flavor of such things as network communication, cache, databases, sync is implemented manually for each system.

public interface NetworkHook{
    public void sendMessage(Service service, String data);
}

Ideally, we want to be compatible with Android Gingerbread (http://upload.wikimedia.org/wikipedia/commons/e/ee/Android_historical_version_distribution_-_vector.svg)

jdk 1.7

IntelliJ 

> Download the Android SDK and the GWT SDK

> Set the GWT variable, then import the project. If setting the variable after importing, restart IntelliJ.

> Link them to IntelliJ, after cloning

> Genymotion, for a faster AVD

### Ambitious Plan for Cross-Compiling

* A Java core library (Jar) will contain a majority of the logic.
* That library is cross-compiled using GWT and j2ObjC. Our GWT app is entirely client-based.
* A Couchbase server will contain our database. **This is where ALL to important stuff happens**.
* A Sync Framework will connect the web clients and the mobile clients to the Couchbase server.
* A web server may be used to proxy requests, or to send push notifitications. **We do not have any business logic running on that server** (Surprise!! The architecture is upside down).
* PouchDb, Couchbase-lite-android, and Couchbase-lite-ios are used to connect to the SyncFramework for our different plateforms. They should only sync what they need (i.e. security is an issue here).
* Push notifications are based on GCM, Apple Push Notifications, and WebSocket/Flash/long-polling.
* We will use this charming library (https://github.com/goodow/realtime-json) to marshall our data from JSON (for Couchbase) to Java/JS/ObjC and back.


### Advantages of the Ambitious Plan

* All applications work offline automatically.
* Most code is shared.
* We use a minimal number of libraries, which reduces development and maintenance.
* The libraries used are known and tested.

### Potential Drawbacks

* No control over (1) what gets synced (security!), as far as I know and (2) sparing the network connection.
* High level of abstraction.