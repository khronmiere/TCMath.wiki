# **Updating `TCMathConfig` Settings in Project Settings**

The `TCMathConfig` class allows you to configure parameters for **Exponential Decay Interpolation** within the **Project Settings** UI. If you need to update these values, follow the steps below.

---

## **📌 Where to Find the Settings in Unreal Engine**
1. Open **Unreal Engine**.
2. Navigate to **Edit** → **Project Settings**.
3. Scroll down to the **TCMath Settings** section (or search for `"TCMath"` in the search bar).
4. Adjust the values under **"Exponential Decay Interpolation | Dead Zone"** as needed.

---

## **🔧 Manually Updating Values in the `DefaultEngine.ini`**
If you prefer to update the settings manually via the configuration file, follow these steps:

1. Open your project folder.
2. Locate the `DefaultEngine.ini` file:
   ```
   YourProject/Config/DefaultEngine.ini
   ```
3. Add or modify the following section:

   ```ini
   [/Script/TCMath.TCMathConfig]
   FloatInterpolationDeadZone=0.2
   VectorInterpolationDeadZone=0.6
   RotatorInterpolationDeadZone=1.5
   ```

4. Save the file and restart Unreal Engine to apply changes.

---

## **💾 Updating Values Dynamically in C++**
If you need to modify these settings at runtime and save them, you can use the following code:

```cpp
#include "TCMathConfig.h"

void UpdateInterpolationSettings()
{
    // Get the mutable config object
    UTCMathConfig* Settings = GetMutableDefault<UTCMathConfig>();

    if (Settings)
    {
        // Modify values
        Settings->FloatInterpolationDeadZone = 0.15f;
        Settings->VectorInterpolationDeadZone = 0.55f;
        Settings->RotatorInterpolationDeadZone = 1.2f;

        // Save the updated config to DefaultEngine.ini
        Settings->SaveConfig();
    }
}
```

---

## **🛠️ Debugging & Verification**
- To check if the values are being applied correctly, you can log them:
  ```cpp
  const UTCMathConfig* Settings = GetDefault<UTCMathConfig>();
  UE_LOG(LogTemp, Log, TEXT("Float Dead Zone: %f"), Settings->FloatInterpolationDeadZone);
  ```
- If changes don’t persist:
  - Make sure Unreal Engine isn’t **overwriting** `DefaultEngine.ini`.
  - Try modifying the settings from **Project Settings** UI instead.