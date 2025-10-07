# Fingerprint Access on Android Devices

Getting a raw fingerprint image from an Android device — even if you’re developing a system app or have access to the hardware — is **not allowed** through the Android SDK or NDK for security and privacy reasons.

## 🚫 What You Cannot Do

- You **cannot** access or extract the actual fingerprint image (the bitmap or sensor data) from the fingerprint sensor.
- Android’s biometric APIs only provide authentication results — e.g., success, failure, or error — **not** the raw fingerprint data.
- The fingerprint hardware (like your MediaTek MT6768’s sensor) is managed through a **Trusted Execution Environment (TEE)**. Data never leaves secure hardware.

## ✅ What You Can Do

If your goal is to **authenticate users** with a fingerprint or biometric prompt, you can use the official **AndroidX Biometric API**:

```kotlin
import androidx.biometric.BiometricManager
import androidx.biometric.BiometricPrompt
import androidx.core.content.ContextCompat

val executor = ContextCompat.getMainExecutor(this)
val biometricPrompt = BiometricPrompt(this, executor,
    object : BiometricPrompt.AuthenticationCallback() {
        override fun onAuthenticationSucceeded(result: BiometricPrompt.AuthenticationResult) {
            super.onAuthenticationSucceeded(result)
            // User authenticated successfully
        }

        override fun onAuthenticationError(errorCode: Int, errString: CharSequence) {
            super.onAuthenticationError(errorCode, errString)
            // Handle errors
        }

        override fun onAuthenticationFailed() {
            super.onAuthenticationFailed()
            // Fingerprint not recognized
        }
    })

val promptInfo = BiometricPrompt.PromptInfo.Builder()
    .setTitle("Authenticate")
    .setSubtitle("Use your fingerprint")
    .setNegativeButtonText("Cancel")
    .build()

biometricPrompt.authenticate(promptInfo)
```

## 🧠 Custom ROM or System-Level Development

If you truly need fingerprint images (for example, for research, testing, or hardware driver work):

- You must access the **fingerprint HAL (Hardware Abstraction Layer)**.
- The relevant source code lives in AOSP under: hardware/interfaces/biometrics/fingerprint/

- The data stream between the HAL and TEE is **not publicly documented** and is vendor-specific (e.g., MediaTek’s implementation).

In that case, you would need:

- OEM documentation or **NDK HAL access** from MediaTek.
