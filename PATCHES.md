# Windows Optimizations & Curated Patches Reference

Complete reference for all Windows-native and curated downstream patches in this repository.

## 1. Windows-Specific Optimizations, Privacy, and Fixes (`patches/ungoogled-chromium/windows/`)

### 1.1 Speed & Optimization
- `windows-common-optimizations.patch`: Applies stronger compiler optimizations across all Windows versions (x64, x86, and ARM64) for faster page loading and rendering, lighter runtime checks in release builds, and quieter build logs.
- `windows-enable-dtlto.patch`: Speeds up linking across multiple CPU cores when building the browser (does not change browsing behavior).
- `windows-x64-optimizations.patch`: Only used for 64-bit Intel/AMD (x64) builds. Enables newer CPU instructions (AVX2/FMA era) for better speed while avoiding slower instructions on some processors.

### 1.2 Privacy, Features, and Everyday Use
- `windows-additional-feature-overrides.patch`: Turns off a large bundle of built-in annoyances and background features by default:
  - Disables built-in AI assistants (such as Glic / Gemini-in-Chrome), on-device AI helpers, and DevTools AI features.
  - Stops speculative background preloading, telemetry, taskbar pinning/shortcut background tasks, and extra metrics databases.
  - Disables location headers, online/on-device omnibox scoring helpers, extra web payment flows, automatic bookmark sync in signed-out transport mode, and clipboard scanning hooks.
  - Improves background tab freezing, tab closing responsiveness, and unnecessary window frame redraws on Windows.
- `windows-multiple-search-engines-context-menu.patch`: Adds multiple search engine choices to the right-click menu when you highlight text. Turn it on in `chrome://flags#enable-multiple-search-engines-context-menu` or with `--enable-multiple-search-engines-context-menu`.
- `windows-disable-encryption.patch`: Adds an optional `--disable-encryption` flag (also in `chrome://flags`) so cookies, passwords, and settings aren't tied to one Windows PC. Useful mainly for portable setups on an already encrypted drive.
- `windows-disable-machine-id.patch`: Adds an optional `--disable-machine-id` flag (also in `chrome://flags`) to stop generating a machine-specific ID tied to your user data folder.
- `windows-disable-download-warning-prompt.patch`: Turns off built-in download danger warning prompts so downloads aren't automatically flagged or blocked.
- `windows-disable-event-log.patch`: Stops the browser and its helper services from writing entries to the Windows Event Log.
- `windows-disable-rlz.patch`: Removes Google RLZ promotional tracking cleanup code from the installer and uninstaller.
- `windows-disable-jumplist-history.patch`: Stops saving frequently visited sites and recently closed tabs to the Windows taskbar right-click menu (Jump List).
- `windows-disable-antivirus-metrics-provider.patch`: Stops startup checks that read antivirus, TPM, memory, and hardware info and cuts out extra background helper processes.
- `windows-disable-default-browser-startup-metrics.patch`: Stops reading Windows registry timestamps used to track default-browser switches at startup.
- `windows-disable-pepc-elements.patch`: Disables special webpage buttons that ask for permissions or app installs inline, reducing clickjacking and misleading prompts.
- `windows-disable-ai-page-content-tracking.patch`: Stops background scanning of webpage forms, password fields, images, and layouts for AI content extraction.
- `windows-hide-navigator-webdriver.patch`: Hides the browser flag that marks sessions as automated, reducing false "bot" blocks on normal websites.
- `windows-spoof-webgpu-adapter-info.patch`: Reports cleaner, more consistent graphics card info through WebGPU so it matches WebGL and gives away less about your hardware.
- `windows-deterministic-canvas-noise.patch`: Adds subtle, consistent noise to Canvas graphics to make browser fingerprinting harder without distorting solid colors or normal shapes.
- `windows-spoof-webgl-params.patch`: Standardizes over 80 WebGL graphics details and protects pixel readbacks to reduce hardware fingerprinting.
- `windows-restore-webgl-pixel-local-storage-draft.patch`: Keeps a niche WebGL graphics extension hidden behind draft settings so ordinary websites cannot use it.
- `windows-timezone-sandbox.patch`: Lets you run the browser with a custom timezone using `--timezone`, independent of your Windows clock.
- `windows-permissions-consistency.patch`: Keeps what websites see about permission states consistent with the custom permission rules you set in the browser.
- `windows-font-fallback-filter.patch`: Lets you hide selected system fonts from websites using `--font-blacklist` to make font-based tracking harder.
- `windows-media-devices-limit.patch`: Lets you cap how many microphones and cameras websites can see using `--limit-media-devices`.
- `windows-speech-voices-narrow.patch`: Lets you limit how many text-to-speech voices websites can see using `--limit-speech-voices` and tidies up Windows voice names.
- `windows-geolocation-override.patch`: Lets you pass `--geolocation=lat,lng` with subtle, natural movement instead of a frozen fake coordinate.
- `windows-clipboard-off-the-record.patch`: Keeps text and links copied in Incognito windows out of Windows clipboard history (`Win + V`) and cloud clipboard sync.
- `windows-block-tsf-recall-learning.patch`: Tells Windows typing services not to feed your text into Windows 11 Recall snapshots or cloud IME learning.
- `windows-keep-window-open-on-last-tab.patch`: Opens a new blank tab instead of closing the whole browser window when you close your last tab.
- `windows-disable-reading-mode.patch`: Removes Reading Mode buttons, address bar icons, background polling, and internal pages.
- `windows-force-context-menu-on-shift-right-click.patch`: Pressing `Shift + Right-Click` always opens the browser's normal menu even on sites that block right-click, without breaking interactive Canvas/WebGL apps.
- `windows-utility-process-start-hidden.patch`: Hides brief black console window flashes when running background helper processes with `--no-sandbox`.
- `windows-force-text-selection.patch`: Lets you select and copy text on websites that try to block mouse dragging or double-click selection. Holding `Alt` helps select text over links or invisible overlays without triggering accidental downloads, and keeps selected text visible.
- `windows-anti-clipboard-hijack.patch`: Stops websites from tampering with your copy (`Ctrl + C`) actions. It recovers cancelled copies, restores cleared selections, and trims appended "copyright/source link" text or tracking watermarks while leaving emojis and non-English scripts intact. It skips code-copy buttons and apps like Google Docs or VS Code Web, and lets you toggle it for the current tab with `Ctrl + Shift + F8` (resets when you navigate).
- `windows-disable-processor-metrics.patch`: Stops a startup background task that launches a helper process just to gather CPU metrics.
- `windows-disable-storage-durability-metrics.patch`: Turns off a startup probe that collects Windows storage durability metrics.
- `windows-disable-ukm-recording.patch`: Turns off URL-based usage logging (UKM) and stops saving related IDs or unsent logs to disk.
- `windows-purge-legacy-ukm-database.patch`: Deletes any leftover local UKM database files in the background.
- `windows-disable-third-party-origin-trials.patch`: Blocks third-party websites from quietly opting you into experimental features (Origin Trials), and filters out risky experimental, AI, and fingerprinting trials from first-party sites too.
- `windows-disable-additional-web-apis.patch`: Turns off or hides several invasive, AI-related, or hardware-access web features by default (such as WebXR, WebUSB, WebHID, Serial, FedCM, FetchLater, Private State Tokens, foldable screen posture, on-device AI prompt/summarization/embedding APIs, built-in translation and language detection, speech recognition extras, and scroll-to-text links).
- `windows-template-url-prefix-lookup.patch`: Makes address-bar search keyword matching slightly faster under the hood.
- `windows-use-bundled-hyphenation-data.patch`: Uses bundled offline hyphenation dictionaries instead of downloading them from Google.

### 1.3 Build & Packaging Fixes (Behind the Scenes)
These patches do not add or remove user-facing features; they only help the browser compile and package cleanly on Linux for Windows.
- `windows-compile-mini-installer.patch`: Lets the Windows installer build without Windows Event Log files.
- `windows-disable-reorder-fix-linking.patch`: Skips a post-build import-reordering step so cross-platform linking succeeds.
- `windows-disable-clang-version-check.patch`: Allows building with a custom LLVM compiler version.
- `windows-no-unknown-warnings.patch`: Hides harmless unknown-option compiler warnings during the build.
- `windows-fix-python.patch`: Uses the system `python3` during builds instead of Google's bundled Python path.
- `windows-fix-files-cfg-case.patch`: Fixes the letter casing of `d3dcompiler_47.dll` so packaging works on case-sensitive Linux filesystems.
- `windows-fix-missing-includes.patch`: Adds missing header references needed for XML/XSLT code to compile.
- `windows-fix-remove-unused-preferences-fields.patch`: Removes a leftover unused policy setting reference that breaks compilation.
- `windows-fix-building-without-safebrowsing.patch`: Keeps Windows builds working cleanly with Google Safe Browsing disabled.
- `windows-fix-building-with-rust.patch`: Fixes compatibility issues when compiling Rust components for Windows on Linux.
- `windows-fix-rust-toolchain-compat.patch`: Adjusts Rust library and tool settings so the custom toolchain builds properly.
- `windows-fix-complex-builtins.patch`: Supplies missing complex-number math helpers required by Windows Clang builds.
- `windows-fix-typescript-lib-dom.patch`: Applies Chromium's TypeScript type adjustments so web interface files compile without errors.
- `windows-fix-v8-snapshot-toolchain-linux-win-arm64.patch`: Fixes toolchain selection when cross-compiling the ARM64 Windows version on Linux.

## 2. Curated Brave Patches (`patches/brave/`)

### 2.1 Less Bloat, Fewer Background Tasks, Less AI
- `disable-web-platform-ai.patch`: Turns off built-in browser AI APIs so websites cannot download or run local language models.
- `consolidated-features-overrides.patch`: Disables a batch of background and promotional features, including speculative preloading/prerendering, Optimization Guide, Compose, Glic, DevTools AI, tab hover thumbnails, rich omnibox suggestions, extra commerce updates, Privacy Sandbox enforcement, and history clustering helpers.
- `kill-profile-reset-report-uploader.patch`: Stops sending diagnostic reports to Google when you reset a browser profile.
- `chrome-browser-media-webrtc-webrtc_event_log_uploader.cc.patch`: Blocks uploading WebRTC call/event logs to Google servers.
- `chrome-browser-media-webrtc-webrtc_log_uploader.cc.patch`: Stops uploading WebRTC text logs and deletes leftover local call-dump files.
- `third_party-blink-renderer-platform-runtime_enabled_features.json5.patch`: Disables JavaScript self-profiling, extension script tagging, speculative prerendering, and the experimental Controlled Frame feature.
- `chrome-browser-optimization_guide-chrome_browser_main_extra_parts_optimization_guide.cc.patch`: Stops Google's Optimization Guide service from starting up with the browser.
- `components-optimization_guide-core-delivery-prediction_model_component_configs.cc.patch`: Stops downloading Optimization Guide prediction models in the background.
- `chrome-browser-predictors-loading_predictor_config.cc.patch`: Disables the background page-loading predictor database and its worker thread.
- `chrome-browser-ui-hats-hats_service_desktop.cc.patch`: Turns off Google's "Happiness Tracking" user survey popups.
- `chrome-common-profiler-thread_profiler_configuration.cc.patch`: Disables background performance profiling collection.
- `components-heap_profiling-in_process-heap_profiler_parameters.cc.patch`: Disables background memory profiling reports.

### 2.2 Security & Privacy Protections
- `crashpad-prune-win-environment-block.patch`: Strips Windows environment variables from crash reports so secrets or tokens aren't accidentally included.
- `fsa-restrict-to-opfs.patch`: Prevents websites from using the File System Access API to browse or modify your real folders, limiting it to the site's private browser storage.
- `defer-permission-prompts-to-load.patch`: Waits until a page finishes loading before showing permission popups, helping prevent accidental clicks.
- `content-browser-background_fetch-background_fetch_delegate_proxy.cc.patch`: Blocks Background Fetch requests in Incognito mode to prevent cookie leaks.
- `components-password_manager-core-browser-password_form_filling.cc.patch`: Requires you to click or interact before saved passwords autofill, so hidden forms cannot silently steal them.
- `chrome-browser-external_protocol-external_protocol_handler.cc.patch`: Asks for confirmation before letting a website open your mail app via `mailto:` links.
- `services-device-public-cpp-device_features.cc.patch`: Adds clear Allow / Ask / Block controls for motion and device sensor permissions.
- `components-password_manager-core-browser-features-password_features.cc.patch`: Disables metrics reporting for on-device password encryption.
- `components-one_time_tokens-core-common-one_time_token_features.cc.patch`: Disables autofill's Gmail one-time-code fetching service.
- `third_party-blink-common-features.cc.patch`: Stops webpages from eagerly preloading links before you click them.
- `chrome-browser-enterprise-data_protection-data_protection_features.cc.patch`: Disables an enterprise default that forces downloads to cloud storage.
- `chrome-browser-default_browser-default_browser_features.cc.patch`: Disables built-in default-browser nag prompts.
- `components-autofill-core-browser-studies-autofill_experiments.cc.patch`: Blocks uploading saved credit cards to Google Payments.
- `chrome-browser-autofill-autofill_image_fetcher_factory.cc.patch`: Stops fetching remote credit card and merchant icons in Autofill.
- `chrome-browser-extensions-api-webrtc_logging_private-webrtc_logging_private_api.cc.patch`: Blocks extensions from accessing tabs to capture WebRTC logs or call dumps.

### 2.3 Tabs & Everyday Usability
- `tab-close-button-threshold.patch`: Keeps the close (`×`) button visible even on narrower inactive tabs.
- `pip-allow-full-window-size.patch`: Lets you resize Picture-in-Picture video windows as large as you want.
- `download-context-menu-actions.patch`: Adds "Copy Download Link", "Remove from list", and "Delete local file" actions to downloads.
- `suppress-undo-tab-close-toast.patch`: Lets pinned tabs close immediately without a confirmation popup.
- `chrome-browser-ui-toasts-toast_controller.cc.patch`: Hides minor pop-up banners for link copied, image copied, and added to reading list.
- `chrome-browser-ui-omnibox-omnibox_controller.cc.patch`: Stops the address bar from prefetching search suggestions in the background.
- `disable-global-signin-promos.patch`: Turns off the refreshed Windows first-run sign-in prompt.
- `chrome-browser-ui-tabs-recent_tabs_sub_menu_model.cc.patch`: Removes Google sign-in ads from the Recent Tabs menu when signed out.
- `chrome-browser-ui-webui-theme_source.cc.patch`: Fixes a potential crash in the Profile Picker when theme data isn't ready yet.
- `ui-gfx-image-image_skia.cc.patch`: Fixes a potential crash when resizing an empty image.
- `components-omnibox-browser-omnibox_popup_selection.cc.patch`: Hides thumbs up/down feedback button focus highlights in address bar history suggestions.
- `chrome-browser-signin-signin_promo_util.cc.patch`: Skips unnecessary Google upload-service checks when showing the profile button menu.

## 3. Curated Helium Patches (`patches/helium/`)

### 3.1 Lower Memory Use & Faster Startup
- `memory-saving-by-default.patch`: Turns on Memory Saver by default so idle background tabs automatically free RAM.
- `lazy-session-restore.patch`: On startup, loads only the tab you are looking at; other restored tabs wait until you click them.
- `infinite-tab-freezing.patch`: Keeps idle background tabs frozen instead of waking them up periodically.
- `hibernate-tab-context-menu.patch`: Adds a "Hibernate Tab" option to a tab's right-click menu so you can free its memory manually.
- `prioritize-platform-policy-loading.patch`: Loads browser policies earlier during startup to avoid timing glitches.
- `tab-favicon-retention.patch`: Keeps each tab's icon visible while pages reload or sessions restore instead of flashing blank.
- `tab-icon.patch`: Turns hibernated tab icons grayscale so you can tell at a glance which tabs are sleeping.

### 3.2 Visual Polish & Display
- `add-low-power-framerate-flag.patch`: Adds a flag to cap frame rate and save battery on high-refresh-rate screens.
- `dont-antialias-rects.patch`: Fixes faint seam lines and shimmering under Windows display scaling (like 125% or 150%).
- `disable-ink-ripple-effect.patch`: Removes button click ripple animations so the interface feels snappier.
- `fix-windows-ui-position.patch`: Fixes top spacing alignment for tabs and window controls on Windows.
- `generate-standard-qr-codes.patch`: Generates clean, high-contrast black-and-white QR codes without the dinosaur icon in the middle.
- `exclusive-access-bubble.patch`: Speeds up the fullscreen notification animation and gives it a cleaner look.
- `square-interstitial-buttons.patch`: Gives security warning page buttons a cleaner rounded style.
- `toolbar-window-frame-hit-test.patch`: Lets you drag the browser window from empty spaces on the toolbar.
- `remove-toolbar-dividers.patch`: Removes extra vertical divider lines between extension icons and toolbar buttons.
- `improve-flags-webui.patch`: Improves the search box on `chrome://flags` and highlights settings you changed.
- `status-bubble.patch`: Redesigns the bottom-left link preview popup into a compact rounded floating pill.
- `toast.patch`: Makes small notification popups more compact so they cover less of the page.
- `bookmark-button-bg-fix.patch`: Restores classic rounded hover highlights on bookmark bar buttons.

### 3.3 Privacy, Removing Google Services & Network Hardening
- `crash-reporter-privacy-tweaks.patch`: Stops automatic crash uploads, clears the crash client ID, caps crash file size, and strips sensitive command-line values from crash info.
- `remove-history-sync-promo.patch`: Removes the sign-in and sync banner from the History page (`chrome://history`).
- `clear-browsing-data-popup.patch`: Removes the Google Account link from the Clear Browsing Data dialog and expands data choices by default.
- `disable-history-clusters.patch`: Turns off History Clusters (Journeys) grouping and background analysis.
- `split-clienthello.patch`: Splits initial TLS handshake packets into smaller pieces to help resist basic network fingerprinting and SNI filtering.
- `unbreak-chromium-link.patch`: Keeps the Chromium project link on the About page working properly.
- `remove-results-help-link.patch`: Removes the "Google Chrome help" link shown when a settings search finds no results.
- `fix-page-names.patch`: Uses generic "History" and "Profiles" titles instead of Google/Chromium branding.
- `fix-text-on-cookies-page.patch`: Cleans up the example domain text on the third-party cookies settings page so it stays readable.
- `remove-safety-hub-entry-points.patch`: Removes leftover Safety Hub sections from the Privacy and Site Settings pages.
- `clean-omnibox-suggestions.patch`: Removes shortcut cards for passwords, cards, addresses, sync, safety checks, translate, tips, and Google Workspace from the address bar.
- `ridiculous-google-compat-exceptions.patch`: Preserves a few hardcoded Google/YouTube domain checks needed for compatibility (such as legacy WebAuthn logins).
- `degoogle-context-menu.patch`: Removes Google, AI, Live Caption, Translate, Reading Mode, Reading List, Send Tab to Self, QR code, and similar clutter from right-click menus.
- `fix-instance-id-stuck.patch`: Prevents internal tasks from getting stuck when Google Cloud Messaging is unreachable.
- `omnibox-default-search-icon.patch`: Uses a simple built-in search icon instead of downloading search engine icons.
- `break-favicons.patch`: Stops sending startup network requests to fetch default search engine icons.
- `remove-unused-ai-resources.patch`: Strips unused AI side-panel assets from the package to keep install size smaller.
- `remove-unused-ntp-resources.patch`: Removes unused Microsoft sign-in and compose-box assets from the New Tab page.
- `remove-experimental-webui.patch`: Turns off experimental web-based popups and removes unused UI assets.

### 3.4 Convenience & Control
- `force-paste-action.patch`: Lets you paste into text boxes on websites that try to block pasting.
- `close-tabs-to-left.patch`: Adds a "Close tabs to the left" item to the tab right-click menu.
- `open-new-tabs-next-to-active-tab-option.patch`: Adds an option to open new tabs right next to your current tab instead of at the end.
- `disable-user-education-nags.patch`: Hides feature tour popups, tips, and promo bubbles.
- `disable-outdated-build-detector.patch`: Removes the yellow "out of date" warning banner.
- `disable-annoying-infobars.patch`: Hides the PDF banner and other intrusive startup bars.
- `disable-fedcm-bubble.patch`: Suppresses third-party "Sign in with..." account picker popups (FedCM).
- `add-more-zoom-presets.patch`: Adds extra zoom percentage steps for finer page scaling.
- `center-window-on-launch.patch`: Opens the browser centered on your screen on first launch.
- `hide-page-actions-flag.patch`: Adds a flag to hide extra action icons inside the address bar.
- `hide-pip-live-caption-button.patch`: Hides the Live Caption button inside Picture-in-Picture windows.
- `disable-live-caption-completely.patch`: Turns off the Live Caption feature and its background service entirely.
- `disable-non-standard-auth-features.patch`: Disables non-standard web login and credential features (email verification protocol, digital credentials, and SMS WebOTP).
- `remove-dead-toolbar-actions.patch`: Removes unused Google toolbar and side-panel shortcuts (such as Lens and Passwords shortcuts).
- `remove-reading-list-from-app-menu.patch`: Removes Reading List from the bookmarks menu.
- `remove-dead-profile-actions.patch`: Removes Google account and sync shortcuts from the profile menu.
- `clean-up-installed-extension-bubble.patch`: Simplifies the popup shown after installing an extension.
- `disable-tab-group-editor-footer.patch`: Removes tutorial text from the tab group editor popup.
- `bookmark-open-all-confirmation-flag.patch`: Asks for confirmation before opening 15 or more bookmarks at once.
- `add-default-browser-reject-button.patch`: Adds a "Don't ask again" button to the default browser prompt.
- `remove-devtools-annoyances.patch`: Removes AI promos, feedback surveys, and Google sync sections from Developer Tools.
- `disable-side-panel-flyover.patch`: Uses smoother side-panel resizing on Windows to avoid choppy page jumps.
- `simplify-side-panel-position.patch`: Removes experimental contextual panels and simplifies side-panel placement to a plain Left / Right choice.
- `fix-tab-sync-unreached-error.patch`: Fixes a crash that could happen when closing tabs inside saved tab groups.
- `enable-screenshots.patch`: Turns on the built-in screenshot tool by default.
- `bundle-elevation-service.patch`: Includes Windows' helper elevation service in the installer for system-wide installs.
- `bundle-hyphenation-data.patch`: Bundles offline hyphenation dictionaries inside the installer.

## 4. Curated Cromite Patches (`patches/cromite/`)

### 4.1 Anti-Fingerprinting
- `Fonts-fingerprinting-mitigation.patch`: Limits which local fonts websites can detect.
- `Media-fingerprinting-mitigations.patch`: Limits video hardware/codec checks websites can run to identify your device.
- `Reduce-input-capability-fingerprinting-through-normalization.patch`: Reports more generic mouse, pen, and touch details so devices look more alike.
- `Disable-support-for-pointer-device-id.patch`: Stops websites from seeing unique stylus pen IDs.
- `Keyboard-protection-flag.patch`: Adds a flag to stop websites from reading your physical keyboard layout.
- `Set-caret-blink-interval-to-default.patch`: Uses a standard text-cursor blink speed so websites cannot use it as a fingerprint.
- `Disable-Viewport-Segments.patch`: Hides a foldable-screen layout feature from ordinary websites.
- `Disable-idle-detection.patch`: Stops websites from detecting when you step away from your computer.
- `Disable-visited-pseudo-class.patch`: Stops websites from probing CSS styling to guess which links you have visited.
- `Disable-css-preferred-text-scale.patch`: Hides your preferred text-scaling setting from websites via CSS.
- `Disable-prefers-reduced-transparency-media-query.patch`: Hides your reduced-transparency accessibility preference from websites.
- `Disable-CSSDynamicRangeLimit.patch`: Keeps a newer display dynamic-range CSS feature hidden from ordinary websites.
- `Add-a-flag-to-disable-GamePad-API.patch`: Adds a flag to disable game controller access on websites.
- `Disable-Web-Bluetooth-by-default-in-desktop-platforms.patch`: Turns off Bluetooth access for websites by default on desktop.
- `Partition-MediaDeviceId-by-default.patch`: Hides your camera list until you actually grant media permission.
- `Override-Navigator-Language.patch`: Lets you report a different browser language to mask your real system language.

### 4.2 Cleanup & Site Isolation
- `Immediately-destroy-shared-workers-when-closing-the-page.patch`: Stops background shared-worker scripts as soon as you close the page using them, freeing memory right away.
- `Keep-ComputePressure-disabled.patch`: Keeps the API that lets websites watch your CPU load turned off.
- `Keep-disabled-CpuPerformance.patch`: Keeps the API that lets websites benchmark your CPU turned off.
- `Lock-Profile-Cookie-Database.patch`: Locks the active cookie database so other programs on your PC cannot easily read your live session cookies.
- `Remove-window-name-on-cross-origin-navigation.patch`: Clears hidden `window.name` data when you move to a different website, blocking a common tracking trick.
- `Clear-CORS-Preflight-Cache-on-clearing-data.patch`: Also clears cached cross-site permission checks whenever you clear browsing data.
- `Disable-Service-and-Shared-workers-on-3P-iframe.patch`: Blocks background worker scripts inside embedded third-party frames.

### 4.3 Network Privacy
- `Reduce-HTTP-headers-in-DoH-requests-to-bare-minimum.patch`: Sends only essential headers in encrypted DNS (DoH) requests.
- `Replace-DoH-probe-domain-with-RIPE-domain.patch`: Checks encrypted DNS connectivity using `example.com` instead of Google's `www.gstatic.com`.
- `Disable-requests-for-single-word-Omnibar-searches.patch`: Stops single-word searches in the address bar from sending accidental local network lookups.
- `Enable-Global-Privacy-Control.patch`: Automatically sends the "do not sell or share my data" Global Privacy Control signal to websites.
- `Remove-auth-header-upon-cross-origin-redirect.patch`: Removes login credentials from headers when a website redirects you to a different domain.
- `Enable-Do-Not-Track-by-default.patch`: Sends the "Do Not Track" request header by default alongside Global Privacy Control.

### 4.4 Windows Compatibility & Extensions
- `Override-the-MV2-deprecation.patch`: Keeps older Manifest V2 extensions (such as uBlock Origin MV2) working.
- `WIN-disable-annotate-downloads.patch`: Stops Windows from attaching the "downloaded from the internet" warning tag to downloaded files.
- `WIN-Add-some-prefs-to-secure-preferences.patch`: Protects key permission allowlists (file picker, autoplay, screen capture) against tampering by outside programs.
- `WIN-Disable-first-run.patch`: Skips the first-run welcome/setup screen on Windows.
- `WIN-Disable-search-for-image.patch`: Removes the "Search image with Google" option from right-click menus.
- `WIN-Fix-log-to-file.patch`: Rotates old browser log files with timestamps on startup and tidies up console logging output.
