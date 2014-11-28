The crux of the idea is to have the mid-level and high-level code in a Java library with hooks back to the underlying system. The library can be translated in any language, with a Java GWT server in the backend (though a REST server might be better. Hmm....), and the UI, as well as the local flavor of such things as network communication, cache, databases, sync is implemented manually for each system.

public interface NetworkHook{
    public void sendMessage(Service service, String data);
}

Ideally, we want to be compatible with Android Gingerbread (http://upload.wikimedia.org/wikipedia/commons/e/ee/Android_historical_version_distribution_-_vector.svg)

Eclipse 
> http://developer.android.com/sdk/installing/index.html (step 1 and 2 --support library)

> GWT SDK, Google Plugin for Eclipse

> http://download.eclipse.org/technology/m2e/releases

> Genymotion + Eclipe plugin, for a faster AVD