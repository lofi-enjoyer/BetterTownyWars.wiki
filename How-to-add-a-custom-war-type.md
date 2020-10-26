## Adding BetterTownyWars as a dependency

### Maven

1. Add the Jitpack repository (if you haven't yet)
```
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>
```

2. Add the dependency
```
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>
```

### Gradle

1. Add the Jitpack repository (if you haven't yet)
```
allprojects {
    repositories {
        ...
        maven { url 'https://jitpack.io' }
    }
}
```

2. Add the dependency
```
dependencies {
    implementation 'com.github.aurgiyalgo:BetterTownyWars:Tag'
}
```

### plugin.yml

Add BetterTownyWars as a dependency with the line `depend: [BetterTownyWars]` (if you have any other dependency just separate them with a comma `depend: [ExamplePlugin, BetterTownyWars]`)

## Creating the War object

1. Create the class for your custom war and extend the abstract class War (do not forget to add the constructor and unimplemented methods!).
```
...
import com.aurgiyalgo.BetterTownyWars.wars.War;

public class ExampleWar extends War {

        public ExampleWar(String type, long endTime) {
		super(type, endTime);
	}

	@Override
	protected void onMemberJoin(UUID member) {
		
	}

	@Override
	protected void onMemberLeave(UUID member) {
		
	}

	@Override
	protected void onWarDeclare() {
		
	}

	@Override
	protected void onWarFinish() {
		
	}

	@Override
	protected void onWarPeace() {
		
	}

	@Override
	protected void onMemberRequestPeace(UUID member) {
		
	}

	@Override
	protected void onPlayerKill(Player victim, Player killer) {
		
	}

	@Override
	public void enablePvP() {
		
	}

	@Override
	public void disablePvP() {
		
	}

	@Override
	public void setupWar() {
		
	}

	@Override
	public String getMemberName(UUID member) {
		return null;
	}

}
```

2. Customize your war as you wish, and have in mind at the `War#setup()` method. It will be executed when loading your war from save files on startup, when the constructor is not called to create the object.

3. You can declare any variable in the class. However, if you want any of them to be saved in the files on the server shutdown you have to mark them with the `@Expose` annotation, provided by Google using Gson library.

## Registering the war

On the `onEnable` method of your plugin just use 
```
WarType.addWarType("PUT_A_NAMESPACE_ID_HERE", "(here goes the public name of the war)", ExampleWar.class);
```