# Variables

## modId

``private final String modId;``

is set in public Config(String modId), contains the config's associated modId

## values

``protected final Map<String, Object> values = new LinkedHashMap<>();``

this is a map of every value loaded from the config but only the ones that are in expected's expects (initialised above, stuff added in other methods)

## expectedDefaults

``protected final Map<String, Object> expectedDefaults = new LinkedHashMap<>();``

this is a map of expected's expect's default values ( initialised above, stuff added in expected() )

## syncSide

``protected Map<String, SyncSide> syncSide = new HashMap<>();``

this maps values to their respective sync sides

## serverValues

``private final Map<String, Object> serverValues = new LinkedHashMap<>();``

is a map which contains every value who have their sync side set to SERVERONLY

## SyncSide

(not to be confused with syncSide which contains the actual values' sync sides)

``public enum SyncSide { SERVER_ONLY, CLIENT_ONLY, SYNCED }``

this is just use in expect() to tell which sync side the value is going to be.



# Methods

## bindPath

``void bindPath(Path ConfigDir, boolean isServer)``

is a provided method used to link a config to a path on the host machine, the ConfigDir is exactly that path. the boolean, isServer is used to differentiate between using config/modid.sncf and config/server/modid.sncf.
I separated where client configs and server configs are stored because I wasn't originally sure whether the C2S config change payload was working correctly but now I kept it separate just to not make it confusing.

## getFilePath

``public Path getFilePath()``

is a provided method that just returns the binded path from bindPath

## getModId

``public String getModId()``

is a provided method that just returns the modid associated with the config.

## expect

``public void expect(String key, Object defaultValue, SyncSide side)``

this is a provided method to be used inside of expected() to tell the serpentine loader which values the mod needs from its config.

## getExpectedDefaults

``public Map<String, Object> getExpectedDefaults()``

is a provided method used to get every default value from expected()'s expect calls

## expected

``public abstract void expected()``

is an abstract method needing to be implemented by whatever extends the Config class, this should be filled with ``expect()`` calls such as:

expect("examplemob_health", 10, SyncSyde.SERVER_ONLY);

## noFileInit

``public void noFileInit()``

is an optional method that can be implemented by whatever extends the Config class, it is called when no config file was found for the mod id given by the config. You should do this to setup your default values onto your config's variables.

## afterLoad

``public void afterLoad()``

this is another optional method, it is called after successfully validating the config file and making sure every expected value is there.

## save

``public abstract void save()``

this is an abstract method needing to be implemented by whatever extends the Config class, it just dictates how the config should be saved. You can find a good example [here](https://raw.githubusercontent.com/programming-artist-py/serpentine/refs/heads/master/src/main/java/penguin/serpentine/core/example/ExampleConfig.java) of a config which has a save which works for most use cases of save

## updateValues

``public void updateValues(Map<String, Object> updates)``

this is a provided method which just updates ``values``



# I'll update this later for the rest of the Config class