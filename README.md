# rec-room-obfstuff

written by @fade1079 on discord
if you need help lmk on discord

## Finding Instantiate

The instantiate methods are located in:

```text
RecRoom.Networking.Instantiation.Runtime.dll
RecRoom.Networking
```

### Method parameters

The main instantiate method has these parameters:

```text
(System.String, UnityEngine.Vector3, UnityEngine.Quaternion, UnityEngine.Vector3, RecRoom.Foundation.ViewId, RecRoom.DataLayer.CreationInstantiationParameters, System.Boolean)
```

The method below it has:

```text
(RecRoom.Networking.InstantiateParameters&)
```

The method above it has:

```text
(System.String, UnityEngine.Vector3, UnityEngine.Quaternion, System.Object[])
```

### Regex searches (another method) 

**Main regex:**

```regex
public\s+static\s+GameObject.*string.*Vector3.*Quaternion
```

**Alternative regex:**

```regex
public\s+static\s+GameObject.*string.*Vector3.*Quaternion.*bool.*bool
```

The alternative also searches for two `bool` parameters.

### Identifying the methods

You should see a few results, including these methods:

```csharp
public static GameObject Instantiate
public static GameObject InstantiateEx
public static GameObject InstantiateSceneObjectEx
public static GameObject InstantiateSceneObject
```

**Important:** These methods may appear in a different order depending on the version, so don't rely on their order.

The exact parameter types and method names may also vary between versions.

# Finding Dodgeball Methods like set_Thrower, set_IsAlive etc

Search for:
```
class Dodgeball
```
Inside the class, look for these 6 methods:
```
private bool OBF() { }

private void OBF(bool OBF) { }

private OBF OBF() { }

private void OBF(OBF OBF) { }

private OBF OBF() { }

private void OBF(OBF OBF) { }
```
They should appear in this order:
1. get_IsAlive
2. set_IsAlive
3. get_Thrower
4. set_Thrower
5. get_FirstHitPlayer
6. set_FirstHitPlayer
some notes: photon player, method names, parameter names and other types may be obfuscated, use the return types, parameter types, and method order to identify them.


## Finding Set Text

### MultiPlayerEditableText

Inside the `MultiPlayerEditableText` class.

The method will look like:

```csharp
private void OBF(int OBF, string OBF, bool OBF, bool OBF) { }
```

### Older versions (possibly 2020)

In older versions, the method may not be obfuscated and will look like:

```csharp
private void SynchronizedMessageSet(int i, string newMessage) { }
```

### MultiPlayerEditableTextV2

Inside the `MultiPlayerEditableTextV2` class, look for these method signatures:

```csharp
METHOD(System.Void, (MultiPlayerEditableText*, System.Int32, System.String, System.Boolean, System.Boolean, MethodInfo*))

METHOD(System.Void, (MultiPlayerEditableTextV2*, System.String, MethodInfo*))
```

**SynchronizedMessageSet will look like:**

```csharp
private void OBF(string OBF, bool OBF) { }
```



## Finding OpRaiseEvent

**Regexes:**

```regex
^(?=.*\bpublic\b)(?=.*\boverride\b)(?=.*\bbool\b)(?=.*\bbyte\b)(?=.*\bobject\b).*$
```

and

```regex
^(?=.*\bpublic\b)(?=.*\bvirtual\b)(?=.*\bbool\b)(?=.*\bbyte\b)(?=.*\bobject\b).*$
```

**OpRaiseEvent will look like:**

```csharp
OBF(byte OBF, object OBF, OBF OBF, SendOptions OBF) { }
```

There are multiple results, so look for the one matching:

```csharp
 bool OpRaiseEvent(byte eventCode, object customEventContent, RaiseEventOptions raiseEventOptions, SendOptions sendOptions) { }
```


## How to find get_health and set_health

1. Search for `MasterRestorePlayerHealth`.

2. You should find 2 results.

**First result:**
- This one takes a `PhotonPlayer`.

**Second result:**
- This is the obfuscated method directly below the first one.
- It is another `MasterRestorePlayerHealth`, but is obfuscated with different parameters.

It should look something like this:

```csharp
public void MasterRestorePlayerHealth(obf, obf, int obf, float obf) { }

private void obf(GameCombatManager.obf, int obf, float obf) { }
```

3. Check the first parameter of the second method. (PlayerData is obfuscated though!) It should be:

```csharp
GameCombatManager.PlayerData
```

## Finding get_health and set_health

4. Search for:

```csharp
class GameCombatManager.THENAMEYOUFOUND
```

Replace `THENAMEYOUFOUND` with the class name you found in the previous step.

5. Inside that class, count down to the 5th method.

It should look something like:

```csharp
public int obf() { }
```

This is `get_health`.

6. Directly below it, you should find:

```csharp
public void obf(int obf) { }
```

This is `set_health`.


## GetMasterClient

Search for:

`"Func<String,String>"`

Alternatively, search for:

`"System.Func<System.String,System.String>"`

with a `dump.cs` file: (in a dump with the system. before the data types)
1. Open the file.
2. Search for `(System.Func<System.String,System.String>)`.
3. Locate the last result.
4. Count backwards 11 entries.

Alternatively, search for `PhotonPlayer` (PhotonPlayer is obfuscated in mosty builds so check it by searching get_photonplayer and getting the return value. look for `public static PhotonPlayerYouFound`, then inspect each match.

## set master

## Finding SetMasterClient

Use this regex in Notepad++:

```regex
public\s+static\s+bool\s+\w+\s*\(\s*PHOTONPLAYERNAME\s+\w+\s*\)
```

**Important:** Replace `PHOTONPLAYERNAME` with the obfuscated PhotonPlayer type from your own build.

### How to find your PhotonPlayer type

1. Search for `get_PhotonPlayer`.
2. Look for something similar to:

```csharp
public OBFUSCATEDNAME get_PhotonPlayer() { }
```

3. Copy the obfuscated return type. It will look like a random combination of letters.
4. Replace `PHOTONPLAYERNAME` in the regex with that type.

For example, if your build uses `IJBHGCPJGCH`, the regex becomes:

```regex
public\s+static\s+bool\s+\w+\s*\(\s*IJBHGCPJGCH\s+\w+\s*\)
```

5. Search using the updated regex.

The method name and parameter name can change between builds, so the regex uses `\w+` to match them.

shittier method:
search term -> `"RecRoom.Networking.Instantiation.Runtime.dll", "RecRoom.Networking"`

find out what NAME is. just search somethinng like `get_NetworkedPlayer` you'll see `RecRoom.Networking.DataTypes.JNIVCIZIPSX` JNIVCIZIPSX will be different.

```csharp
System.Boolean NAME1(RecRoom.Networking.DataTypes.NAME)
```

NAME is obfuscated, just try a few of these until they're right

- 1 param
- `RecRoom.Networking.DataTypes.JNIVCIZIPSX` (last result)
- `MNBQIABPYXS` is the name (not for all builds)

not last result, but go to last result then

```csharp
System.Boolean with 1 param(RecRoom.Networking.DataTypes.name)
```

inside `"RecRoom.Networking.Instantiation.Runtime.dll", "RecRoom.Networking"`,

looks like:

```csharp
System.Boolean EKOJRVGZPFD(RecRoom.Networking.DataTypes.JNIVCIZIPSX)
```

(different names though , VJZKYKLEVCC , JNIVCIZIPSX)

next 2 above it are both RecRoom.Networking.DataTypes.

then 2 Booleans above that.

---

## Playerlist

### Finding get_playerList and get_otherPlayers

1. Search for `Get_PhotonPlayer`.

2. Look for a method similar to this:

```csharp
public OBFUSCATEDPHOTONPLAYER get_PhotonPlayer() { }
```

The return type `OBFUSCATEDPHOTONPLAYER` will be obfuscated. It might look like random letters, for example:

```csharp
public IJBHGCPJGCH get_PhotonPlayer() { }
```

3. Copy the obfuscated type name and add `[]` to the end.

For example, if the type is `IJBHGCPJGCH`, search for:

```csharp
IJBHGCPJGCH[]
```

4. Search through the results until you find a group of methods that looks similar to this:

```csharp
public static obfuscated obfuscated() { }

public static obfuscated[] obfuscated() { }

public static obfuscated[] obfuscated() { }

public static IReadOnlyList<obfuscated> obfuscated(bool obfuscated) { }
```

5. There should be two methods that return an obfuscated array:

```csharp
public static obfuscated[] obfuscated() { }
```

- **First one:** `get_playerList`
- **Second one:** `get_otherPlayers`

The method names will be obfuscated, so use their order to identify them.

### Alternative Method to find get_playerlist and get_otherPlayers

1. Search for:

```text
"RecRoom.Networking.Instantiation.Runtime.dll"
```

2. Then search for:

```text
System.Collections.Generic.IReadOnlyList<
```

There should be 2 results, similar to:

```csharp
System.Collections.Generic.IReadOnlyList<RecRoom.Networking.DataTypes.JNIVCIZIPSX> YENVYXZQREK(System.Boolean)

System.Collections.Generic.IReadOnlyList<RecRoom.Networking.DataTypes.JNIVCIZIPSX> ZXOGAFLDDTP(System.Boolean)
```

3. Above them, you should find a method similar to:

```csharp
RecRoom.Networking.DataTypes.JNIVCIZIPSX ENKLWSKEEBX(System.Int32)
```

The names and types may change between builds, so look at the method structure rather than relying on the exact obfuscated names.

## getExecParams

search for `"Assembly-CSharp.dll", "RecRoom.Systems.PlayerRoles", "PlayerRoomRoleManager", ".ctor", 0` params

```csharp
System.Void .ctor()
```

below that is:

```csharp
Circuits.Dynamic.Api.AQJBJOMITDO KBFPZLHJWJV()
```

(again the names might be different AQJBJOMITDO, KBFPZLHJWJV)

---

## trygenquestgift

- at the end of QuestManager
- you'll see private static void .cctor() { } above that is public void .ctor() { } and above that is trygenquestgift, private void THISISOBFUSCATEDPROBABLY(int32_t THISISOBFUSCATEDPROBABLY) { }

---

## getcv2manager

- search for internal static CircuitsV2Manager
- inside RecRoom.Debugging, UgcWatchdog

---

## Fire (for paintball burst gun)

inside recroom.tools.weapons, BurstFireGun

first method with a float arg so like:

```csharp
private void THISISOBFUSCATEDPROBABLY( float THISISOBFUSCATEDPROBABLY) { }
```

---

## set ammunition

regex for set annunition:

```regex
protected\s+void\s+[A-Za-z0-9_]+\s*\(\s*(?:\s+)?int\s+\w+\s*,\s*(?:\s+)?int\s+\w+\s*\)
```

below ForceAmmunitionValuesOnSpawn,

this is what it would look like:

```csharp
protected void THISISOBFUSCATEDPROBABLY(int32_t THISISOBFUSCATEDPROBABLY, int32_t THISISOBFUSCATEDPROBABLY) { }
```

---

## get_HasBulletDrop

under set_BlockFireAnimation in rangedwepaon

will look like:

```csharp
public bool THISISOBFUSCATEDPROBABLY() { }
```

---

## getRangedWeaponScreenToolBehaviorConfig

(this is mostly for stuff like no recoil)

```csharp
private RangedWeaponScreenToolBehaviorConfig THISISOBFUSCATEDPROBABLY() { }
```

so just search RangedWeaponScreenToolBehaviorConfig

now once you find that, search it again or a few more times then you will find the fields, so like `public bool applyRecoil;`

---

## Photon Player To String

this is probably not obfuscated but Photon Player To String

```csharp
public override string ToString() { }
```

no namespace

below it is:

```csharp
public string THISISOBFUSCATEDPROBABLY() { }

public override bool Equals(object THISISOBFUSCATEDPROBABLY) { }

public override int GetHashCode() { }

protected internal void THISISOBFUSCATEDPROBABLY( int THISISOBFUSCATEDPROBABLY) { }

public bool THISISOBFUSCATEDPROBABLY(Hashtable THISISOBFUSCATEDPROBABLY, Hashtable THISISOBFUSCATEDPROBABLY, THISISOBFUSCATEDPROBABLY THISISOBFUSCATEDPROBABLY) { }

private bool THISISOBFUSCATEDPROBABLY() { }
```

then it's the end.

## Destroy's

```csharp
public static void THISISOBFUSCATEDPROBABLY(
    PhotonView THISISOBFUSCATEDPROBABLY,
    THISISOBFUSCATEDPROBABLY.THISISOBFUSCATEDPROBABLY THISISOBFUSCATEDPROBABLY
) { }

public static void THISISOBFUSCATEDPROBABLY(
    GameObject THISISOBFUSCATEDPROBABLY,
    THISISOBFUSCATEDPROBABLY.THISISOBFUSCATEDPROBABLY THISISOBFUSCATEDPROBABLY
) { }
```

BUT If you look at the enum containing `DestroyImmediately`, `DisembodyOnly` and `None` with the values, then you will find this. Once you find `THISISOBFUSCATEDPROBABLY.THISISOBFUSCATEDPROBABLY`, search for it in your dump until you find something like what is above.

```csharp
// Namespace: 
private enum THISISOBFUSCATEDPROBABLY.THISISOBFUSCATEDPROBABLY
{
    // Fields
    public int value__; // 0x10

    public const THISISOBFUSCATEDPROBABLY.THISISOBFUSCATEDPROBABLY None = 0;
    public const THISISOBFUSCATEDPROBABLY.THISISOBFUSCATEDPROBABLY DisembodyOnly = 1;
    public const THISISOBFUSCATEDPROBABLY.THISISOBFUSCATEDPROBABLY DestroyImmediately = 131072;
}
```
# Finding Set_Ping

Both methods are in the `Player` class.

Find:

```csharp
public virtual int get_Ping() { }
```

The method directly below it should be:

```csharp
private void OBF(int OBF) { }
```

This is `set_Ping(int value)`.

---

# Finding Set_PlayerId

In the `Player` class, find:

```csharp
public int get_PlayerId() { }
```

The method directly below it should be:

```csharp
private void OBF(int OBF) { }
```

# Finding Set_DominantHand

In the `Player` class, find:

```csharp
public PlayerHand get_DominantHand() { }
```

The method directly below it should be:

```csharp
private void OBF(PlayerHand OBF) { }
```

This is `set_DominantHand(PlayerHand value)`.

---

# Finding Set_IsRespawning

In the `Player` class, find:

```csharp
public bool get_IsRespawning() { }
```

The method directly below it should be:

```csharp
private void OBF(bool OBF) { }
```

This is `set_IsRespawning(bool value)`.

This is `set_PlayerId(int value)`.

# Finding Set_LastSpawnPosition

In the `Player` class, find:

```csharp
public virtual Vector3 get_LastSpawnPosition() { }
```

The method directly below it should be:

```csharp
private void OBF(Vector3 OBF) { }
```

This is `set_LastSpawnPosition(Vector3 value)`.

---

# Finding Set_LastSpawnRotation

In the `Player` class, find:

```csharp
public virtual Quaternion get_LastSpawnRotation() { }
```

The method directly below it should be:

```csharp
private void OBF(Quaternion OBF) { }
```

This is `set_LastSpawnRotation(Quaternion value)`.

---

# Finding Set_IsInitialized

In the `Player` class, find:

```csharp
public virtual bool get_IsInitialized() { }
```

The method directly below it should be:

```csharp
private void OBF( bool OBF) { }
```

This is `set_IsInitialized(bool value)`.

# Finding OnDodgeballPlayerOut

In the `DodgeballManager` class, find `RpcMasterRequestPlayerOut`.

The method directly above `OnDodgeballPlayerHit` should be:

```csharp
private void OnDodgeballPlayerOut(PhotonPlayer thrower, PhotonPlayer outPlayer, Vector3 hitPoint) { }
```

# Finding OnDodgeballPlayerHit

In the `DodgeballManager` class, find `RpcMasterRequestPlayerOut`.

The method directly above it should be:

```csharp
private void OnDodgeballPlayerHit(PhotonPlayer thrower, PhotonPlayer hitPlayer, Vector3 hitPoint) { }
```

# Finding IsValidHit

In the `DodgeballManager` class, find `RpcMasterRequestPlayerOut`.

The method directly below it should be:

```csharp
private bool IsValidHit(PhotonPlayer thrower, PhotonPlayer outPlayer) { }
```

# Finding Get_isSpawned and Set_isSpawned (`Player` class)

Find:

```csharp
private bool get_isSpawned() { }
```

The setter is:

```csharp
private void OBF(bool OBF) { }
```

# Finding GetHeadScale (`Player` class)

search SetHeadScale you'll see

```csharp
public virtual void SetHeadScale(float OBF) { }
```

`OBF` is the obfuscated parameter name for `newScaleFactor`.

The method directly below `SetHeadScale` should be:

```csharp
private void OBF() { }
```

This is `GetHeadScale`.

# finding obscured types in il2cpp

in this tutorial im going to show how to identify the conversion methods for codestage anti cheat toolkit (actk) obscured types when looking through il2cpp dumps.

actk uses obscured types to make values harder to read directly from memory. some examples are `ObscuredInt`, `ObscuredFloat`, `ObscuredBool` and `ObscuredString`.

the main thing to look for is the method parameters and return type. the method names are obfuscated, so i'll just call them `OBF`.

## how to identify the methods

when looking through a class, check for methods that use both the normal type and the obscured type.

there are two conversions to look for:

- normal type to obscured type
- obscured type back to normal type

the method name doesnt really matter here. the types are what tell you what the method does.

## ObscuredBool

the dump contains these methods:

```csharp
public static ObscuredBool OBF(ref bool value);
public static bool OBF(ref ObscuredBool value);
```

the first method takes a normal `bool` and returns an `ObscuredBool`.

the second takes an `ObscuredBool` and returns a normal `bool`.

## ObscuredInt

```csharp
public static ObscuredInt OBF(ref int value);
public static int OBF(ref ObscuredInt value);
```

same thing here, just with `int`.

the first method converts an int into an `ObscuredInt`, while the second converts it back into a normal int.

## ObscuredFloat

```csharp
public static ObscuredFloat OBF(ref float value);
public static float OBF(ref ObscuredFloat value);
```

these are the two conversion methods for `ObscuredFloat`.

one takes a normal float and returns the obscured version. the other takes the obscured value and returns a normal float.

you might also notice that the internal `hiddenValue` field uses an int. this is part of the type's internal storage, so dont assume every field has to use the same type as the value itself.

## ObscuredLong

```csharp
public static ObscuredLong OBF(ref long value);
public static long OBF(ref ObscuredLong value);
```

these follow the same pattern as the other types.

the first method returns an `ObscuredLong`, and the second returns a normal `long`.

## ObscuredUInt

the dump contains:

```csharp
public static ObscuredUInt OBF(ref uint value);
```

this one takes a normal `uint` and returns an `ObscuredUInt`.

i couldnt identify the reverse conversion from the signatures provided, so dont assume the other methods are conversion methods just because they use `uint`.

## ObscuredByte

the methods shown in the dump are:

```csharp
public static byte OBF(ref byte value);
public static byte OBF(ref byte value, ref byte key);
```

neither method returns an `ObscuredByte`, and neither takes one as a parameter.

because of that, these signatures alone dont show a normal-to-obscured or obscured-to-normal conversion.

there is also an instance method:

```csharp
public byte OBF();
```

this returns a normal byte, but the signature alone isnt enough to say exactly what it does.

## ObscuredChar

the dump contains:

```csharp
public static char OBF(ref char value);
public static char OBF(ref char value, ref char key);
```

these methods return a normal `char`, not an `ObscuredChar`.

there is also:

```csharp
public char OBF();
```

this is an instance method that returns a char. its exact purpose would need to be checked from the method implementation.

## summary

| type | normal to obscured | obscured to normal |
|---|---|---|
| ObscuredBool | found | found |
| ObscuredInt | found | found |
| ObscuredFloat | found | found |
| ObscuredLong | found | found |
| ObscuredUInt | found | not identified |
| ObscuredByte | not identified | not identified |
| ObscuredChar | not identified | not identified |

## things to keep in mind

- dont rely on the obfuscated method names.
- check the return type and parameters.
- `ref` is important, so dont ignore it.
- a method using a primitive type isnt automatically a conversion method.
- helper methods can have similar signatures, so check the implementation if its unclear.
- these types are structs, so their handling in il2cpp can be different from normal class objects.

also keep in mind that dumps can look different between game versions and actk versions, so the methods you find might not match these examples exactly.

# finding photonplayer methods in il2cpp

in this part i'll go over how to find some of the methods inside the `PhotonPlayer` class.

the method names might be obfuscated, so i'll use `OBF` for the obfuscated names.

## finding PhotonPlayer

first you need to find the photon player reference.

search for something like `get_photonPlayer` and check its return type.

once you have the return type, go to that class. it should be the `PhotonPlayer` class.

make sure you're looking at the correct class, since names can be obfuscated.

## get_Nickname and set_Nickname

inside the `PhotonPlayer` class, look around the 13th and 14th methods.

they should be:

```csharp
public virtual string OBF() { } // get_Nickname

public virtual void OBF(string OBF) { } // set_Nickname
```

the first method returns a string and has no parameters, so this is the nickname getter.

the second takes a string and returns void, so this is the nickname setter.

## get_UserID and set_UserID

these are located below `set_Nickname`.

look for:

```csharp
public string OBF() { } // get_UserID

internal void OBF(string OBF) { } // set_UserID
```

the first returns a string with no parameters.

the second takes a string and returns void.

in the dump i checked, these are around the 15th and 16th methods in the class.

## ToStringFull

the normal `ToString()` method should look like this:

```csharp
public override string ToString() { }
```

right below it, there should be another method:

```csharp
public string OBF() { } // ToStringFull
```

so it should look something like:

```csharp
public override string ToString() { }

public string OBF() { } // ToStringFull
```

## get_IsInactive and set_IsInactive

look for these two methods around the 11th and 12th methods in the class.

```csharp
public bool OBF() { } // get_IsInactive

internal void OBF(bool OBF) { } // set_IsInactive
```

in the dump, these are below a method that looks like:

```csharp
private virtual IDictionary<object, object> OBF() { }
```

the first method returns a bool, and the second takes a bool.

## get_IsLocal and set_IsLocal

these should be around the 18th and 19th methods in the class.

```csharp
public bool OBF() { } // get_IsLocal

protected internal void OBF(bool OBF) { } // set_IsLocal
```

again, check the return type and parameters to tell them apart from other obfuscated methods.

## SetCustomProperties

this method normally looks like:

```csharp
public void SetCustomProperties(
    Hashtable propertiesToSet,
    Hashtable expectedValues,
    WebFlags webFlags
) { }
```

when obfuscated, the method name and parameter names may look different, but the parameter types should still help identify it.

in the dump i checked, this is the second-to-last method in the `PhotonPlayer` class.

near the end of the class, you should also see:

```csharp
public void OBF(
    Hashtable OBF,
    Hashtable OBF,
    WebFlags OBF
) { } // SetCustomProperties

private void OBF() { } // SetPlayerNameProperty
```

## PhotonPlayer class

all of these methods are inside:

```csharp
public class PhotonPlayer :
    IComparable<PhotonPlayer>,
    IComparable<int>,
    IEquatable<PhotonPlayer>,
    IEquatable<int>
{
    // methods are obfuscated in the dump
}
```

## summary

| method | what to look for |
|---|---|
| get_Nickname | returns string, no parameters |
| set_Nickname | takes string, returns void |
| get_UserID | returns string, no parameters |
| set_UserID | takes string, returns void |
| ToStringFull | returns string, no parameters, below ToString |
| get_IsInactive | returns bool, no parameters |
| set_IsInactive | takes bool, returns void |
| get_IsLocal | returns bool, no parameters |
| set_IsLocal | takes bool, returns void |
| SetCustomProperties | takes two Hashtables and a WebFlags |

**note:** the method positions are based on the dump i checked. they can change between photon versions, game versions or builds, so dont rely on the method number alone. always check the class, return type and parameters aswell.

### Finding OnPlayerKilled and OnMiscKilledPlayer

1. Open the `PaintballManager` class in the decompiled game code.
2. Search for:
   ```cpp
   public override bool LocalPlayerHasGameActivity() { }
   ```
3. Scroll down below this method.
4. You should find two obfuscated methods.

**OnPlayerKilled**
```cpp
private void OBF(OBF, OBF, Weapon OBF, OBF, Vector3 OBF, Vector3 OBF, int OBF, GameCombatManager.OBF) { }
```

**OnMiscKilledPlayer**
```cpp
private void OBF(OBF, OBF, Vector3 OBF, GameCombatManager.OBF) { }
```

**Note:** in the `PaintballManager` class

I will probably add more to this but i think this is enough
