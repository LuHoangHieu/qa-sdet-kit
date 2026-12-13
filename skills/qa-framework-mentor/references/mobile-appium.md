# Mobile App Automation Standard (Appium 3.x + WebdriverIO TypeScript)

Use this guide when setting up or auditing Mobile App automation (Android/iOS native or hybrid apps) with **Appium 3.x + WebdriverIO (TypeScript)**.

> **Important Scope Check:** Playwright handles **Mobile Web & Browser Emulation** (including WebKit/Safari emulation), **not** native `.apk` / `.ipa` apps. Use **Appium** for native mobile apps.

## 1. Machine Preflight (Check Before Installing Anything)

On Windows PowerShell / macOS / Linux, verify installed runtimes first (`Node >= 20 LTS`, `Java 11/17+ LTS` + `JAVA_HOME`, `ANDROID_HOME`):
```bash
node -v
java -version
adb devices                  # Confirms Android SDK Platform-Tools & running Emulator
npx appium --version
npx appium driver list --installed   # Expect uiautomator2 (Android) and/or xcuitest (iOS on macOS)
```

**Recommended `tsconfig.json` for WebdriverIO + Appium TS:**
Use `"module": "NodeNext"`, `"moduleResolution": "NodeNext"` (or `"ESNext"` + `"bundler"` for native ESM) and `"types": ["node", "@wdio/globals/types", "@wdio/mocha-framework", "expect-webdriverio"]` so `browser`, `$`, `$$`, `describe`, `it`, and `expect` resolve cleanly.

**No Blind Locator Guessing:** Always inspect the native UI tree via **Appium Inspector** or `driver.getPageSource()` before writing Screen Object selectors.

**Free Practice APKs (never commit `.apk`/`.ipa` to git):**
* React Native demo store: `saucelabs/my-demo-app-rn` (GitHub Releases -> `Android-MyDemoAppRN.*.apk`)
* Native Android demo store: `saucelabs/my-demo-app-android` (GitHub Releases)

---

## 2. Standard Directory Structure (TypeScript)

```text
project-root/
├── .github/workflows/
│   └── mobile-appium.yml
├── .agents/
│   └── qa-project-context.md
├── config/
│   └── wdio.android.conf.ts
├── tests/
│   ├── screens/                   # Screen Object Model (BaseScreen + LoginScreen...)
│   │   ├── base.screen.ts
│   │   └── login.screen.ts
│   ├── specs/
│   │   └── login.spec.ts
│   └── data/
│       └── users.data.ts
├── apps/                          # Local downloaded APKs (git-ignored!)
├── .env.example
├── .gitignore                     # Must include apps/*.apk, *.ipa, allure-results/
├── .nvmrc
├── .prettierrc.json
├── AGENTS.md
├── eslint.config.mjs
├── package.json
├── README.md
└── tsconfig.json
```

---

## 3. Selector Priority (Speed & Stability)

1. **Accessibility ID (`~id`)** — fastest and works cross-platform (`content-desc` on Android, `accessibilityIdentifier` on iOS): `driver.$('~test-Username')`
2. **Platform-Native Selectors** — Android `UiSelector` (`android=new UiSelector().text("Login")`) or iOS Predicate String / Class Chain
3. **XPath** — **last resort only** (slow, especially on iOS, and brittle on layout changes)

---

## 4. Essential Rules, Capabilities & Patterns

* **Language Lock:** Default strictly to **TypeScript** via WebdriverIO (`@wdio/cli`, `@wdio/appium-service`, `@wdio/mocha-framework`). Do not mix plain `.js` test files into a `.ts` project.
* **W3C Capabilities (`appium:` prefix required) & Windows-safe `wdio.android.conf.ts` Blueprint:**
  ```typescript
  // config/wdio.android.conf.ts
  import path from 'node:path';
  import type { Options } from '@wdio/types';

  export const config: Options.Testrunner = {
    runner: 'local',
    specs: ['../tests/specs/**/*.spec.ts'],
    services: [['appium', { args: { relaxedSecurity: true } }]],
    capabilities: [{
      platformName: 'Android',
      'appium:automationName': 'UiAutomator2',
      'appium:deviceName': process.env.ANDROID_DEVICE_NAME ?? 'Android Emulator',
      'appium:app': path.resolve(process.cwd(), process.env.ANDROID_APP_PATH ?? './apps/my-demo-app.apk'),
      'appium:autoGrantPermissions': true,
    }],
    framework: 'mocha',
    reporters: ['spec', ['allure', { outputDir: 'allure-results' }]],
    afterTest: async (_test, _ctx, { passed }) => {
      if (!passed) await browser.takeScreenshot();
    },
  };
  ```
  ```typescript
  // tests/screens/base.screen.ts
  export abstract class BaseScreen {
    protected async waitAndTap(selector: string, timeout = 10_000): Promise<void> {
      const el = $(selector);
      await el.waitForDisplayed({ timeout });
      await el.click();
    }
  }
  ```
* **No fixed sleeps:** Never use `browser.pause(3000)` or `Thread.sleep()`. Use `await element.waitForDisplayed({ timeout: 10_000 })` or `waitForEnabled()`.
* **Guard platform-specific commands:** Always branch on `driver.isAndroid` / `driver.isIOS` before calling platform-only APIs (`hideKeyboard`, Android `mobile: shell`, iOS `mobile: alert`).
* **Use W3C Actions for gestures:** Deprecated `TouchAction` is removed in Appium 2+/3+. Use `driver.action('pointer', ...)` or WebdriverIO gesture helpers.
* **Real mobile edge cases to cover:** Runtime permission dialogs, soft keyboard covering inputs, app background/foreground (`terminateApp` / `activateApp`), deep links, orientation changes, and offline/poor network handling.
* **Reporting:** Configure `@wdio/spec-reporter` for console output and optionally `@wdio/allure-reporter` (`allure-results/` git-ignored) for rich HTML reports with failure screenshots attached via `afterTest` hook (`await browser.takeScreenshot()`).
* **ESLint v9 Flat Config (`eslint.config.mjs`):** TypeScript handles WebdriverIO globals (`$`, `$$`, `browser`, `driver`, `describe`, `it`) via `tsconfig.json` `"types"`, so disable `no-undef` on `.ts` files to avoid false positives:
  ```javascript
  // eslint.config.mjs
  import js from '@eslint/js';
  import tseslint from 'typescript-eslint';

  export default tseslint.config(
    { ignores: ['node_modules/**', 'allure-results/**', 'allure-report/**'] },
    js.configs.recommended,
    ...tseslint.configs.recommended,
    {
      files: ['tests/**/*.ts', 'config/**/*.ts'],
      rules: {
        'no-undef': 'off',
      },
    },
  );
  ```

## 5. Verification Commands

```bash
npx appium driver list --installed
npx tsc --noEmit
npx eslint tests/ config/
npx prettier --check .
npx wdio run ./config/wdio.android.conf.ts
```
