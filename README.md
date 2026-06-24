<html lang="en"><head>
<!-- Playables SDK -->
<script>// Playables SDK v1.0.0
// Game lifecycle bridge: rAF-based game-ready detection + event communication
(function() {
  'use strict';

  // Idempotency: skip if already initialized (e.g., server-side injection
  // followed by client-side inject-javascript via the Bloks webview component).
  if (window.playablesSDK) return;

  var HANDLER_NAME = 'playablesGameEventHandler';
  var ANDROID_BRIDGE_NAME = '_MetaPlayablesBridge';
  var RAF_FRAME_THRESHOLD = 3;

  var gameReadySent = false;
  var firstInteractionSent = false;
  var errorSent = false;
  var frameCount = 0;
  var originalRAF = window.requestAnimationFrame;

  // --- Transport Layer ---

  function hasIOSBridge() {
    return !!(window.webkit &&
              window.webkit.messageHandlers &&
              window.webkit.messageHandlers[HANDLER_NAME]);
  }

  function hasAndroidBridge() {
    return !!(window[ANDROID_BRIDGE_NAME] &&
              typeof window[ANDROID_BRIDGE_NAME].postEvent === 'function');
  }

  function isInIframe() {
    return !!(window.parent && window.parent !== window);
  }

  function sendEvent(eventName, payload) {
    var message = {
      type: eventName,
      payload: payload || {},
      timestamp: Date.now()
    };

    if (hasIOSBridge()) {
      try {
        window.webkit.messageHandlers[HANDLER_NAME].postMessage(message);
      } catch (e) { /* ignore */ }
      return;
    }

    if (hasAndroidBridge()) {
    try {
      var p = payload || {};
      p.__secureToken = window.__fbAndroidBridgeAuthToken || '';
      p.timestamp = message.timestamp;
      window[ANDROID_BRIDGE_NAME].postEvent(
        eventName,
        JSON.stringify(p)
      );
    } catch (e) { /* ignore */ }
    return;
  }

    if (isInIframe()) {
      try {
        window.parent.postMessage(message, '*');
      } catch (e) { /* ignore */ }
      return;
    }
  }

  // --- rAF Game-Ready Detection ---

  function onFrame() {
    if (gameReadySent) return;

    frameCount++;
    if (frameCount >= RAF_FRAME_THRESHOLD) {
      gameReadySent = true;
      sendEvent('game_ready', {
        frame_count: frameCount,
        detected_at: Date.now()
      });
      return;
    }

    originalRAF.call(window, onFrame);
  }

  if (originalRAF) {
    window.requestAnimationFrame = function(callback) {
      if (!gameReadySent) {
        return originalRAF.call(window, function(timestamp) {
          frameCount++;
          if (frameCount >= RAF_FRAME_THRESHOLD && !gameReadySent) {
            gameReadySent = true;
            sendEvent('game_ready', {
              frame_count: frameCount,
              detected_at: Date.now()
            });
          }
          callback(timestamp);
        });
      }
      return originalRAF.call(window, callback);
    };
  }

  // --- First User Interaction Detection ---

  function setupFirstInteractionDetection() {
    var events = ['touchstart', 'mousedown', 'keydown'];

    function onFirstInteraction() {
      if (firstInteractionSent) return;
      firstInteractionSent = true;
      sendEvent('user_interaction_start', null);

      for (var i = 0; i < events.length; i++) {
        document.removeEventListener(events[i], onFirstInteraction, true);
      }
    }

    for (var i = 0; i < events.length; i++) {
      document.addEventListener(events[i], onFirstInteraction, true);
    }
  }

  if (document.readyState === 'loading') {
    document.addEventListener('DOMContentLoaded', setupFirstInteractionDetection);
  } else {
    setupFirstInteractionDetection();
  }

  // --- Auto Error Capture ---

  window.addEventListener('error', function(event) {
    if (errorSent) return;
    errorSent = true;
    sendEvent('error', {
      message: event.message || 'Unknown error',
      source: event.filename || '',
      lineno: event.lineno || 0,
      colno: event.colno || 0,
      auto_captured: true
    });
  });

  window.addEventListener('unhandledrejection', function(event) {
    if (errorSent) return;
    errorSent = true;
    var reason = event.reason;
    sendEvent('error', {
      message: (reason instanceof Error) ? reason.message : String(reason),
      type: 'unhandled_promise_rejection',
      auto_captured: true
    });
  });

  // --- Public API ---

  window.playablesSDK = {
    complete: function(score) {
      sendEvent('game_ended', {
        score: score,
        completed: true
      });
    },

    error: function(message) {
      if (errorSent) return;
      errorSent = true;
      sendEvent('error', {
        message: message || 'Unknown error',
        auto_captured: false
      });
    },

    sendEvent: function(eventName, payload) {
      if (!eventName || typeof eventName !== 'string') return;
      sendEvent(eventName, payload);
    }
  };

  // Kick off rAF detection in case no game code calls rAF immediately
  if (originalRAF) {
    originalRAF.call(window, onFrame);
  }
})();</script>
<!-- PLAYABLE_TOUCH_PATCH_V1 --><script>
(function() {
  if (window.__playableTouchPatchInstalled) return;
  window.__playableTouchPatchInstalled = true;
  var origAdd = EventTarget.prototype.addEventListener;
  var blockedTypes = { touchstart: 1, touchmove: 1, wheel: 1 };
  EventTarget.prototype.addEventListener = function(type, listener, options) {
    if (blockedTypes[type]) {
      if (options === undefined || options === null) {
        options = { passive: true };
      } else if (typeof options === 'boolean') {
        options = { capture: options, passive: true };
      } else {
        options = Object.assign({}, options, { passive: true });
      }
    }
    return origAdd.call(this, type, listener, options);
  };
})();
</script><script>window.Intl=window.Intl||{};Intl.t=function(s){return(Intl._locale&&Intl._locale[s])||s;};</script>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Abgram - Chat App</title>
<script src="https://cdn.tailwindcss.com"></script>
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
<script async="" src="https://telegram.org/js/telegram-widget.js?22"></script>
<style>
  :root {
    --pink: #FF69B4;
    --blue: #1E90FF;
    --gradient: linear-gradient(135deg, #FF69B4 0%, #1E90FF 100%);
    --gradient-soft: linear-gradient(135deg, rgba(255,105,180,0.15) 0%, rgba(30,144,255,0.15) 100%);
  }
  
  * {
    -webkit-tap-highlight-color: transparent;
  }
  
  html, body {
    height: 100%;
  }
  
  body {
    font-family: 'Inter', system-ui, -apple-system, sans-serif;
    overscroll-behavior: none;
  }
  
  .gradient-bg {
    background: var(--gradient);
  }
  
  .gradient-text {
    background: var(--gradient);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
  }
  
  .glass {
    background: rgba(255, 255, 255, 0.85);
    backdrop-filter: blur(12px);
    -webkit-backdrop-filter: blur(12px);
  }
  
  .dark .glass {
    background: rgba(30, 30, 40, 0.85);
  }
  
  .chat-bubble-sent {
    background: var(--gradient);
    border-radius: 18px 18px 4px 18px;
  }
  
  .chat-bubble-received {
    background: #f1f5f9;
    border-radius: 18px 18px 18px 4px;
  }
  
  .dark .chat-bubble-received {
    background: #2d3748;
  }
  
  .story-ring {
    background: var(--gradient);
    padding: 2px;
  }
  
  .story-ring-viewed {
    background: #cbd5e1;
  }
  
  .btn-press {
    transition: all 0.2s ease;
    cursor: pointer;
  }
  
  .btn-press:active {
    transform: scale(0.95);
  }
  
  .btn-hover:hover {
    transform: translateY(-2px);
    box-shadow: 0 10px 25px rgba(255, 105, 180, 0.3);
  }
  
  .scroll-hide {
    -ms-overflow-style: none;
    scrollbar-width: none;
  }
  
  .scroll-hide::-webkit-scrollbar {
    display: none;
  }
  
  @keyframes slideUp {
    from {
      opacity: 0;
      transform: translateY(20px);
    }
    to {
      opacity: 1;
      transform: translateY(0);
    }
  }
  
  .animate-slide-up {
    animation: slideUp 0.3s ease-out;
  }
  
  @keyframes pulse-ring {
    0% {
      box-shadow: 0 0 0 0 rgba(255, 105, 180, 0.7);
    }
    70% {
      box-shadow: 0 0 0 10px rgba(255, 105, 180, 0);
    }
    100% {
      box-shadow: 0 0 rgba(255, 105, 180, 0);
    }
  }
  
  .pulse-ring {
    animation: pulse-ring 2s infinite;
  }
  
  .wallpaper-1 { background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); }
  .wallpaper-2 { background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%); }
  .wallpaper-3 { background: linear-gradient(135deg, #4facfe 0%, #00f2fe 100%); }
  .wallpaper-4 { background: linear-gradient(135deg, #FF69B4 0%, #1E90FF 100%); }
  
  .player-progress {
    background: linear-gradient(90deg, var(--pink) 0%, var(--blue) 100%);
  }

  .empty-state-icon {
    background: var(--gradient-soft);
  }
  
  .telegram-login-center {
    display: flex;
    justify-content: center;
    width: 100%;
  }
</style>
<style>*, ::before, ::after{--tw-border-spacing-x:0;--tw-border-spacing-y:0;--tw-translate-x:0;--tw-translate-y:0;--tw-rotate:0;--tw-skew-x:0;--tw-skew-y:0;--tw-scale-x:1;--tw-scale-y:1;--tw-pan-x: ;--tw-pan-y: ;--tw-pinch-zoom: ;--tw-scroll-snap-strictness:proximity;--tw-gradient-from-position: ;--tw-gradient-via-position: ;--tw-gradient-to-position: ;--tw-ordinal: ;--tw-slashed-zero: ;--tw-numeric-figure: ;--tw-numeric-spacing: ;--tw-numeric-fraction: ;--tw-ring-inset: ;--tw-ring-offset-width:0px;--tw-ring-offset-color:#fff;--tw-ring-color:rgb(59 130 246 / 0.5);--tw-ring-offset-shadow:0 0 #0000;--tw-ring-shadow:0 0 #0000;--tw-shadow:0 0 #0000;--tw-shadow-colored:0 0 #0000;--tw-blur: ;--tw-brightness: ;--tw-contrast: ;--tw-grayscale: ;--tw-hue-rotate: ;--tw-invert: ;--tw-saturate: ;--tw-sepia: ;--tw-drop-shadow: ;--tw-backdrop-blur: ;--tw-backdrop-brightness: ;--tw-backdrop-contrast: ;--tw-backdrop-grayscale: ;--tw-backdrop-hue-rotate: ;--tw-backdrop-invert: ;--tw-backdrop-opacity: ;--tw-backdrop-saturate: ;--tw-backdrop-sepia: ;--tw-contain-size: ;--tw-contain-layout: ;--tw-contain-paint: ;--tw-contain-style: }::backdrop{--tw-border-spacing-x:0;--tw-border-spacing-y:0;--tw-translate-x:0;--tw-translate-y:0;--tw-rotate:0;--tw-skew-x:0;--tw-skew-y:0;--tw-scale-x:1;--tw-scale-y:1;--tw-pan-x: ;--tw-pan-y: ;--tw-pinch-zoom: ;--tw-scroll-snap-strictness:proximity;--tw-gradient-from-position: ;--tw-gradient-via-position: ;--tw-gradient-to-position: ;--tw-ordinal: ;--tw-slashed-zero: ;--tw-numeric-figure: ;--tw-numeric-spacing: ;--tw-numeric-fraction: ;--tw-ring-inset: ;--tw-ring-offset-width:0px;--tw-ring-offset-color:#fff;--tw-ring-color:rgb(59 130 246 / 0.5);--tw-ring-offset-shadow:0 0 #0000;--tw-ring-shadow:0 0 #0000;--tw-shadow:0 0 #0000;--tw-shadow-colored:0 0 #0000;--tw-blur: ;--tw-brightness: ;--tw-contrast: ;--tw-grayscale: ;--tw-hue-rotate: ;--tw-invert: ;--tw-saturate: ;--tw-sepia: ;--tw-drop-shadow: ;--tw-backdrop-blur: ;--tw-backdrop-brightness: ;--tw-backdrop-contrast: ;--tw-backdrop-grayscale: ;--tw-backdrop-hue-rotate: ;--tw-backdrop-invert: ;--tw-backdrop-opacity: ;--tw-backdrop-saturate: ;--tw-backdrop-sepia: ;--tw-contain-size: ;--tw-contain-layout: ;--tw-contain-paint: ;--tw-contain-style: }/* ! tailwindcss v3.4.17 | MIT License | https://tailwindcss.com */*,::after,::before{box-sizing:border-box;border-width:0;border-style:solid;border-color:#e5e7eb}::after,::before{--tw-content:''}:host,html{line-height:1.5;-webkit-text-size-adjust:100%;-moz-tab-size:4;tab-size:4;font-family:ui-sans-serif, system-ui, sans-serif, "Apple Color Emoji", "Segoe UI Emoji", "Segoe UI Symbol", "Noto Color Emoji";font-feature-settings:normal;font-variation-settings:normal;-webkit-tap-highlight-color:transparent}body{margin:0;line-height:inherit}hr{height:0;color:inherit;border-top-width:1px}abbr:where([title]){-webkit-text-decoration:underline dotted;text-decoration:underline dotted}h1,h2,h3,h4,h5,h6{font-size:inherit;font-weight:inherit}a{color:inherit;text-decoration:inherit}b,strong{font-weight:bolder}code,kbd,pre,samp{font-family:ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace;font-feature-settings:normal;font-variation-settings:normal;font-size:1em}small{font-size:80%}sub,sup{font-size:75%;line-height:0;position:relative;vertical-align:baseline}sub{bottom:-.25em}sup{top:-.5em}table{text-indent:0;border-color:inherit;border-collapse:collapse}button,input,optgroup,select,textarea{font-family:inherit;font-feature-settings:inherit;font-variation-settings:inherit;font-size:100%;font-weight:inherit;line-height:inherit;letter-spacing:inherit;color:inherit;margin:0;padding:0}button,select{text-transform:none}button,input:where([type=button]),input:where([type=reset]),input:where([type=submit]){-webkit-appearance:button;background-color:transparent;background-image:none}:-moz-focusring{outline:auto}:-moz-ui-invalid{box-shadow:none}progress{vertical-align:baseline}::-webkit-inner-spin-button,::-webkit-outer-spin-button{height:auto}[type=search]{-webkit-appearance:textfield;outline-offset:-2px}::-webkit-search-decoration{-webkit-appearance:none}::-webkit-file-upload-button{-webkit-appearance:button;font:inherit}summary{display:list-item}blockquote,dd,dl,figure,h1,h2,h3,h4,h5,h6,hr,p,pre{margin:0}fieldset{margin:0;padding:0}legend{padding:0}menu,ol,ul{list-style:none;margin:0;padding:0}dialog{padding:0}textarea{resize:vertical}input::placeholder,textarea::placeholder{opacity:1;color:#9ca3af}[role=button],button{cursor:pointer}:disabled{cursor:default}audio,canvas,embed,iframe,img,object,svg,video{display:block;vertical-align:middle}img,video{max-width:100%;height:auto}[hidden]:where(:not([hidden=until-found])){display:none}.fixed{position:fixed}.absolute{position:absolute}.relative{position:relative}.sticky{position:sticky}.inset-0{inset:0px}.inset-x-0{left:0px;right:0px}.bottom-20{bottom:5rem}.left-0{left:0px}.left-0\.5{left:0.125rem}.left-4{left:1rem}.right-0{right:0px}.right-3{right:0.75rem}.right-4{right:1rem}.top-0{top:0px}.top-0\.5{top:0.125rem}.top-1\/2{top:50%}.top-4{top:1rem}.z-10{z-index:10}.z-40{z-index:40}.z-50{z-index:50}.z-\[60\]{z-index:60}.mx-auto{margin-left:auto;margin-right:auto}.mb-1{margin-bottom:0.25rem}.mb-2{margin-bottom:0.5rem}.mb-3{margin-bottom:0.75rem}.mb-4{margin-bottom:1rem}.mb-6{margin-bottom:1.5rem}.mb-8{margin-bottom:2rem}.mr-2{margin-right:0.5rem}.mt-0\.5{margin-top:0.125rem}.mt-1{margin-top:0.25rem}.mt-2{margin-top:0.5rem}.mt-3{margin-top:0.75rem}.block{display:block}.flex{display:flex}.inline-flex{display:inline-flex}.grid{display:grid}.hidden{display:none}.h-1{height:0.25rem}.h-10{height:2.5rem}.h-12{height:3rem}.h-14{height:3.5rem}.h-16{height:4rem}.h-20{height:5rem}.h-24{height:6rem}.h-5{height:1.25rem}.h-6{height:1.5rem}.h-8{height:2rem}.h-full{height:100%}.h-screen{height:100vh}.max-h-48{max-height:12rem}.max-h-\[85vh\]{max-height:85vh}.max-h-full{max-height:100%}.w-0{width:0px}.w-10{width:2.5rem}.w-12{width:3rem}.w-14{width:3.5rem}.w-16{width:4rem}.w-20{width:5rem}.w-24{width:6rem}.w-5{width:1.25rem}.w-8{width:2rem}.w-full{width:100%}.min-w-0{min-width:0px}.max-w-\[500px\]{max-width:500px}.max-w-full{max-width:100%}.max-w-md{max-width:28rem}.flex-1{flex:1 1 0%}.flex-shrink-0{flex-shrink:0}.-translate-y-1\/2{--tw-translate-y:-50%;transform:translate(var(--tw-translate-x), var(--tw-translate-y)) rotate(var(--tw-rotate)) skewX(var(--tw-skew-x)) skewY(var(--tw-skew-y)) scaleX(var(--tw-scale-x)) scaleY(var(--tw-scale-y))}.cursor-pointer{cursor:pointer}.list-inside{list-style-position:inside}.list-decimal{list-style-type:decimal}.grid-cols-4{grid-template-columns:repeat(4, minmax(0, 1fr))}.flex-col{flex-direction:column}.items-end{align-items:flex-end}.items-center{align-items:center}.justify-center{justify-content:center}.justify-between{justify-content:space-between}.justify-around{justify-content:space-around}.gap-1{gap:0.25rem}.gap-2{gap:0.5rem}.gap-3{gap:0.75rem}.gap-4{gap:1rem}.space-y-1 > :not([hidden]) ~ :not([hidden]){--tw-space-y-reverse:0;margin-top:calc(0.25rem * calc(1 - var(--tw-space-y-reverse)));margin-bottom:calc(0.25rem * var(--tw-space-y-reverse))}.space-y-2 > :not([hidden]) ~ :not([hidden]){--tw-space-y-reverse:0;margin-top:calc(0.5rem * calc(1 - var(--tw-space-y-reverse)));margin-bottom:calc(0.5rem * var(--tw-space-y-reverse))}.space-y-3 > :not([hidden]) ~ :not([hidden]){--tw-space-y-reverse:0;margin-top:calc(0.75rem * calc(1 - var(--tw-space-y-reverse)));margin-bottom:calc(0.75rem * var(--tw-space-y-reverse))}.space-y-4 > :not([hidden]) ~ :not([hidden]){--tw-space-y-reverse:0;margin-top:calc(1rem * calc(1 - var(--tw-space-y-reverse)));margin-bottom:calc(1rem * var(--tw-space-y-reverse))}.space-y-6 > :not([hidden]) ~ :not([hidden]){--tw-space-y-reverse:0;margin-top:calc(1.5rem * calc(1 - var(--tw-space-y-reverse)));margin-bottom:calc(1.5rem * var(--tw-space-y-reverse))}.overflow-hidden{overflow:hidden}.overflow-x-auto{overflow-x:auto}.overflow-y-auto{overflow-y:auto}.truncate{overflow:hidden;text-overflow:ellipsis;white-space:nowrap}.rounded{border-radius:0.25rem}.rounded-2xl{border-radius:1rem}.rounded-3xl{border-radius:1.5rem}.rounded-full{border-radius:9999px}.rounded-xl{border-radius:0.75rem}.rounded-t-3xl{border-top-left-radius:1.5rem;border-top-right-radius:1.5rem}.border{border-width:1px}.border-2{border-width:2px}.border-b{border-bottom-width:1px}.border-t{border-top-width:1px}.border-dashed{border-style:dashed}.border-none{border-style:none}.border-blue-200{--tw-border-opacity:1;border-color:rgb(191 219 254 / var(--tw-border-opacity, 1))}.border-pink-200{--tw-border-opacity:1;border-color:rgb(251 207 232 / var(--tw-border-opacity, 1))}.border-slate-200{--tw-border-opacity:1;border-color:rgb(226 232 240 / var(--tw-border-opacity, 1))}.border-slate-300{--tw-border-opacity:1;border-color:rgb(203 213 225 / var(--tw-border-opacity, 1))}.border-white{--tw-border-opacity:1;border-color:rgb(255 255 255 / var(--tw-border-opacity, 1))}.bg-black{--tw-bg-opacity:1;background-color:rgb(0 0 0 / var(--tw-bg-opacity, 1))}.bg-black\/50{background-color:rgb(0 0 0 / 0.5)}.bg-blue-50{--tw-bg-opacity:1;background-color:rgb(239 246 255 / var(--tw-bg-opacity, 1))}.bg-pink-50{--tw-bg-opacity:1;background-color:rgb(253 242 248 / var(--tw-bg-opacity, 1))}.bg-red-50{--tw-bg-opacity:1;background-color:rgb(254 242 242 / var(--tw-bg-opacity, 1))}.bg-slate-100{--tw-bg-opacity:1;background-color:rgb(241 245 249 / var(--tw-bg-opacity, 1))}.bg-slate-200{--tw-bg-opacity:1;background-color:rgb(226 232 240 / var(--tw-bg-opacity, 1))}.bg-slate-300{--tw-bg-opacity:1;background-color:rgb(203 213 225 / var(--tw-bg-opacity, 1))}.bg-slate-50{--tw-bg-opacity:1;background-color:rgb(248 250 252 / var(--tw-bg-opacity, 1))}.bg-slate-900{--tw-bg-opacity:1;background-color:rgb(15 23 42 / var(--tw-bg-opacity, 1))}.bg-white{--tw-bg-opacity:1;background-color:rgb(255 255 255 / var(--tw-bg-opacity, 1))}.bg-white\/20{background-color:rgb(255 255 255 / 0.2)}.bg-white\/30{background-color:rgb(255 255 255 / 0.3)}.bg-gradient-to-br{background-image:linear-gradient(to bottom right, var(--tw-gradient-stops))}.from-pink-50{--tw-gradient-from:#fdf2f8 var(--tw-gradient-from-position);--tw-gradient-to:rgb(253 242 248 / 0) var(--tw-gradient-to-position);--tw-gradient-stops:var(--tw-gradient-from), var(--tw-gradient-to)}.to-blue-50{--tw-gradient-to:#eff6ff var(--tw-gradient-to-position)}.object-contain{object-fit:contain}.p-3{padding:0.75rem}.p-4{padding:1rem}.p-6{padding:1.5rem}.p-8{padding:2rem}.px-1{padding-left:0.25rem;padding-right:0.25rem}.px-2{padding-left:0.5rem;padding-right:0.5rem}.px-4{padding-left:1rem;padding-right:1rem}.px-6{padding-left:1.5rem;padding-right:1.5rem}.py-0\.5{padding-top:0.125rem;padding-bottom:0.125rem}.py-2{padding-top:0.5rem;padding-bottom:0.5rem}.py-3{padding-top:0.75rem;padding-bottom:0.75rem}.py-4{padding-top:1rem;padding-bottom:1rem}.py-8{padding-top:2rem;padding-bottom:2rem}.pl-12{padding-left:3rem}.pl-8{padding-left:2rem}.pr-4{padding-right:1rem}.text-left{text-align:left}.text-center{text-align:center}.font-mono{font-family:ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace}.text-2xl{font-size:1.5rem;line-height:2rem}.text-3xl{font-size:1.875rem;line-height:2.25rem}.text-4xl{font-size:2.25rem;line-height:2.5rem}.text-lg{font-size:1.125rem;line-height:1.75rem}.text-sm{font-size:0.875rem;line-height:1.25rem}.text-xl{font-size:1.25rem;line-height:1.75rem}.text-xs{font-size:0.75rem;line-height:1rem}.font-bold{font-weight:700}.font-medium{font-weight:500}.font-semibold{font-weight:600}.text-green-500{--tw-text-opacity:1;color:rgb(34 197 94 / var(--tw-text-opacity, 1))}.text-red-600{--tw-text-opacity:1;color:rgb(220 38 38 / var(--tw-text-opacity, 1))}.text-slate-400{--tw-text-opacity:1;color:rgb(148 163 184 / var(--tw-text-opacity, 1))}.text-slate-500{--tw-text-opacity:1;color:rgb(100 116 139 / var(--tw-text-opacity, 1))}.text-slate-600{--tw-text-opacity:1;color:rgb(71 85 105 / var(--tw-text-opacity, 1))}.text-slate-700{--tw-text-opacity:1;color:rgb(51 65 85 / var(--tw-text-opacity, 1))}.text-slate-900{--tw-text-opacity:1;color:rgb(15 23 42 / var(--tw-text-opacity, 1))}.text-white{--tw-text-opacity:1;color:rgb(255 255 255 / var(--tw-text-opacity, 1))}.text-white\/70{color:rgb(255 255 255 / 0.7)}.opacity-60{opacity:0.6}.shadow-2xl{--tw-shadow:0 25px 50px -12px rgb(0 0 0 / 0.25);--tw-shadow-colored:0 25px 50px -12px var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.shadow-lg{--tw-shadow:0 10px 15px -3px rgb(0 0 0 / 0.1), 0 4px 6px -4px rgb(0 0 0 / 0.1);--tw-shadow-colored:0 10px 15px -3px var(--tw-shadow-color), 0 4px 6px -4px var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.shadow-md{--tw-shadow:0 4px 6px -1px rgb(0 0 0 / 0.1), 0 2px 4px -2px rgb(0 0 0 / 0.1);--tw-shadow-colored:0 4px 6px -1px var(--tw-shadow-color), 0 2px 4px -2px var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.outline-none{outline:2px solid transparent;outline-offset:2px}.ring-4{--tw-ring-offset-shadow:var(--tw-ring-inset) 0 0 0 var(--tw-ring-offset-width) var(--tw-ring-offset-color);--tw-ring-shadow:var(--tw-ring-inset) 0 0 0 calc(4px + var(--tw-ring-offset-width)) var(--tw-ring-color);box-shadow:var(--tw-ring-offset-shadow), var(--tw-ring-shadow), var(--tw-shadow, 0 0 #0000)}.ring-pink-400{--tw-ring-opacity:1;--tw-ring-color:rgb(244 114 182 / var(--tw-ring-opacity, 1))}.backdrop-blur{--tw-backdrop-blur:blur(8px);-webkit-backdrop-filter:var(--tw-backdrop-blur) var(--tw-backdrop-brightness) var(--tw-backdrop-contrast) var(--tw-backdrop-grayscale) var(--tw-backdrop-hue-rotate) var(--tw-backdrop-invert) var(--tw-backdrop-opacity) var(--tw-backdrop-saturate) var(--tw-backdrop-sepia);backdrop-filter:var(--tw-backdrop-blur) var(--tw-backdrop-brightness) var(--tw-backdrop-contrast) var(--tw-backdrop-grayscale) var(--tw-backdrop-hue-rotate) var(--tw-backdrop-invert) var(--tw-backdrop-opacity) var(--tw-backdrop-saturate) var(--tw-backdrop-sepia)}.transition-all{transition-property:all;transition-timing-function:cubic-bezier(0.4, 0, 0.2, 1);transition-duration:150ms}.transition-colors{transition-property:color, background-color, border-color, fill, stroke, -webkit-text-decoration-color;transition-property:color, background-color, border-color, text-decoration-color, fill, stroke;transition-property:color, background-color, border-color, text-decoration-color, fill, stroke, -webkit-text-decoration-color;transition-timing-function:cubic-bezier(0.4, 0, 0.2, 1);transition-duration:150ms}.duration-100{transition-duration:100ms}.duration-300{transition-duration:300ms}.hover\:border-pink-400:hover{--tw-border-opacity:1;border-color:rgb(244 114 182 / var(--tw-border-opacity, 1))}.hover\:bg-slate-100:hover{--tw-bg-opacity:1;background-color:rgb(241 245 249 / var(--tw-bg-opacity, 1))}.hover\:bg-slate-800:hover{--tw-bg-opacity:1;background-color:rgb(30 41 59 / var(--tw-bg-opacity, 1))}.hover\:text-slate-600:hover{--tw-text-opacity:1;color:rgb(71 85 105 / var(--tw-text-opacity, 1))}.focus\:ring-2:focus{--tw-ring-offset-shadow:var(--tw-ring-inset) 0 0 0 var(--tw-ring-offset-width) var(--tw-ring-offset-color);--tw-ring-shadow:var(--tw-ring-inset) 0 0 0 calc(2px + var(--tw-ring-offset-width)) var(--tw-ring-color);box-shadow:var(--tw-ring-offset-shadow), var(--tw-ring-shadow), var(--tw-shadow, 0 0 #0000)}.focus\:ring-blue-400:focus{--tw-ring-opacity:1;--tw-ring-color:rgb(96 165 250 / var(--tw-ring-opacity, 1))}.focus\:ring-pink-400:focus{--tw-ring-opacity:1;--tw-ring-color:rgb(244 114 182 / var(--tw-ring-opacity, 1))}@media (prefers-color-scheme: dark){.dark\:border-blue-800{--tw-border-opacity:1;border-color:rgb(30 64 175 / var(--tw-border-opacity, 1))}.dark\:border-pink-800{--tw-border-opacity:1;border-color:rgb(157 23 77 / var(--tw-border-opacity, 1))}.dark\:border-slate-600{--tw-border-opacity:1;border-color:rgb(71 85 105 / var(--tw-border-opacity, 1))}.dark\:border-slate-700{--tw-border-opacity:1;border-color:rgb(51 65 85 / var(--tw-border-opacity, 1))}.dark\:bg-blue-900\/20{background-color:rgb(30 58 138 / 0.2)}.dark\:bg-pink-900\/20{background-color:rgb(131 24 67 / 0.2)}.dark\:bg-red-900\/20{background-color:rgb(127 29 29 / 0.2)}.dark\:bg-slate-600{--tw-bg-opacity:1;background-color:rgb(71 85 105 / var(--tw-bg-opacity, 1))}.dark\:bg-slate-700{--tw-bg-opacity:1;background-color:rgb(51 65 85 / var(--tw-bg-opacity, 1))}.dark\:bg-slate-800{--tw-bg-opacity:1;background-color:rgb(30 41 59 / var(--tw-bg-opacity, 1))}.dark\:bg-slate-800\/50{background-color:rgb(30 41 59 / 0.5)}.dark\:bg-slate-900{--tw-bg-opacity:1;background-color:rgb(15 23 42 / var(--tw-bg-opacity, 1))}.dark\:from-pink-900\/10{--tw-gradient-from:rgb(131 24 67 / 0.1) var(--tw-gradient-from-position);--tw-gradient-to:rgb(131 24 67 / 0) var(--tw-gradient-to-position);--tw-gradient-stops:var(--tw-gradient-from), var(--tw-gradient-to)}.dark\:to-blue-900\/10{--tw-gradient-to:rgb(30 58 138 / 0.1) var(--tw-gradient-to-position)}.dark\:text-slate-100{--tw-text-opacity:1;color:rgb(241 245 249 / var(--tw-text-opacity, 1))}.dark\:text-slate-300{--tw-text-opacity:1;color:rgb(203 213 225 / var(--tw-text-opacity, 1))}.dark\:text-slate-400{--tw-text-opacity:1;color:rgb(148 163 184 / var(--tw-text-opacity, 1))}.dark\:hover\:bg-slate-700:hover{--tw-bg-opacity:1;background-color:rgb(51 65 85 / var(--tw-bg-opacity, 1))}}</style></head>
<body class="bg-slate-50 dark:bg-slate-900 text-slate-900 dark:text-slate-100 transition-colors duration-300">
  
  <!-- Login Screen -->
  <div id="loginScreen" class="fixed inset-0 z-50 flex items-center justify-center gradient-bg p-4">
    <div class="glass rounded-3xl p-8 max-w-md w-full shadow-2xl animate-slide-up">
      <div class="text-center mb-8">
        <div class="w-20 h-20 mx-auto mb-4 rounded-2xl gradient-bg flex items-center justify-center shadow-lg">
          <i class="fas fa-paper-plane text-white text-3xl"></i>
        </div>
        <h1 class="text-4xl font-bold gradient-text mb-2">Abgram</h1>
        <p class="text-slate-600 dark:text-slate-400 mb-6">Fast, secure messaging for everyone</p>
        
        <div id="telegramWidgetContainer" class="telegram-login-center mb-4"><p class="text-sm text-slate-500 dark:text-slate-400">Configure bot username in Settings to enable</p></div>
        
        <button id="githubLoginBtn" class="w-full bg-slate-900 dark:bg-slate-800 hover:bg-slate-800 dark:hover:bg-slate-700 text-white py-4 rounded-xl font-semibold text-lg btn-press btn-hover shadow-lg flex items-center justify-center gap-3 mb-3">
          <i class="fab fa-github text-2xl"></i>
          Login with GitHub
        </button>
        
        <button id="demoLoginBtn" class="w-full gradient-bg text-white py-4 rounded-xl font-semibold text-lg btn-press btn-hover shadow-lg flex items-center justify-center gap-3">
          <i class="fas fa-user-circle text-2xl"></i>
          Demo Login
        </button>
      </div>
      
      <div class="bg-blue-50 dark:bg-blue-900/20 border border-blue-200 dark:border-blue-800 rounded-xl p-4 mb-3">
        <div class="flex gap-3">
          <i class="fas fa-info-circle mt-0.5" style="color: var(--blue)"></i>
          <div class="text-sm">
            <p class="font-semibold text-slate-700 dark:text-slate-300 mb-1">Enable Real Telegram Login</p>
            <p class="text-slate-600 dark:text-slate-400 text-xs">To enable real login, create a bot with @BotFather and add your bot username in Settings. Set your domain in BotFather with /setdomain.</p>
          </div>
        </div>
      </div>

      <div class="bg-slate-50 dark:bg-slate-800/50 border border-slate-200 dark:border-slate-700 rounded-xl p-4 mb-4">
        <div class="flex gap-3">
          <i class="fab fa-github mt-0.5" style="color: var(--pink)"></i>
          <div class="text-sm">
            <p class="font-semibold text-slate-700 dark:text-slate-300 mb-1">Enable GitHub Login</p>
            <p class="text-slate-600 dark:text-slate-400 text-xs">To enable GitHub login, create an OAuth App in GitHub Settings → Developer settings. Add your Client ID in Settings.</p>
          </div>
        </div>
      </div>
      
      <p class="text-center text-sm text-slate-500 dark:text-slate-400">
        By continuing, you agree to our Terms &amp; Privacy Policy
      </p>
    </div>
  </div>

  <!-- Main App -->
  <div id="mainApp" class="hidden max-w-[500px] mx-auto h-screen flex flex-col bg-white dark:bg-slate-800 shadow-2xl relative">
    
    <!-- Header -->
    <header class="glass border-b border-slate-200 dark:border-slate-700 px-4 py-3 sticky top-0 z-40">
      <div class="flex items-center justify-between">
        <div class="flex items-center gap-3">
          <div id="userHeaderAvatar" class="w-10 h-10 rounded-xl gradient-bg flex items-center justify-center overflow-hidden">
            <i class="fas fa-paper-plane text-white"></i>
          </div>
          <div>
            <h1 id="userHeaderName" class="text-xl font-bold gradient-text">Abgram</h1>
            <p id="userHeaderUsername" class="text-xs text-slate-500 dark:text-slate-400">Ready</p>
          </div>
        <div class="flex items-center gap-2">
          <button id="telegramConfigBtn" class="w-10 h-10 rounded-full hover:bg-slate-100 dark:hover:bg-slate-700 flex items-center justify-center btn-press">
            <i class="fab fa-telegram" style="color: var(--blue)"></i>
          </button>
          <button id="githubConfigBtn" class="w-10 h-10 rounded-full hover:bg-slate-100 dark:hover:bg-slate-700 flex items-center justify-center btn-press">
            <i class="fab fa-github" style="color: var(--pink)"></i>
          </button>
          <button id="musicToggleBtn" class="w-10 h-10 rounded-full hover:bg-slate-100 dark:hover:bg-slate-700 flex items-center justify-center btn-press">
            <i class="fas fa-music" style="color: var(--blue)"></i>
          </button>
          <button id="settingsBtn" class="w-10 h-10 rounded-full hover:bg-slate-100 dark:hover:bg-slate-700 flex items-center justify-center btn-press">
            <i class="fas fa-cog text-slate-600 dark:text-slate-300"></i>
          </button>
        </div>
      </div>
    </div></header>

    <!-- Stories Bar -->
    <div class="px-4 py-3 border-b border-slate-200 dark:border-slate-700 bg-white dark:bg-slate-800">
      <div class="flex gap-3 overflow-x-auto scroll-hide">
        <div class="flex flex-col items-center gap-1 flex-shrink-0 btn-press cursor-pointer" id="addStoryBtn">
          <div class="w-16 h-16 rounded-full gradient-bg flex items-center justify-center pulse-ring">
            <i class="fas fa-plus text-white text-xl"></i>
          </div>
          <span class="text-xs text-slate-600 dark:text-slate-400">Add Story</span>
        </div>
        <div id="storiesEmptyState" class="flex-1 flex items-center justify-center px-4">
          <p class="text-xs text-slate-500 dark:text-slate-400">Add your first story</p>
        </div>
      </div>
    </div>

    <!-- Search Bar -->
    <div class="px-4 py-3 bg-white dark:bg-slate-800">
      <div class="relative">
        <i class="fas fa-search absolute left-4 top-1/2 -translate-y-1/2 text-slate-400"></i>
        <input type="text" id="searchInput" placeholder="Search chats..." class="w-full pl-12 pr-4 py-3 rounded-xl bg-slate-100 dark:bg-slate-700 border-none focus:ring-2 focus:ring-pink-400 outline-none text-sm">
      </div>
    </div>

    <!-- Chat List -->
    <div id="chatList" class="flex-1 overflow-y-auto scroll-hide">
      <div id="emptyChatState" class="h-full flex flex-col items-center justify-center p-8 text-center">
        <div class="w-24 h-24 rounded-full empty-state-icon flex items-center justify-center mb-4">
          <i class="fas fa-comments text-4xl gradient-text"></i>
        </div>
        <h3 class="text-xl font-bold mb-2">No chats yet</h3>
        <p class="text-slate-500 dark:text-slate-400 text-sm mb-6">Start a conversation with your contacts</p>
        <button id="newChatBtn" class="gradient-bg text-white px-6 py-3 rounded-xl font-semibold btn-press btn-hover shadow-lg">
          <i class="fas fa-pen mr-2"></i>New Chat
        </button>
      </div>
    </div>

    <!-- Chat Screen -->
    <div id="chatScreen" class="hidden absolute inset-0 z-50 flex flex-col max-w-[500px] mx-auto bg-white dark:bg-slate-800">
      <div class="glass border-b border-slate-200 dark:border-slate-700 px-4 py-3 flex items-center gap-3">
        <button id="backBtn" class="w-10 h-10 rounded-full hover:bg-slate-100 dark:hover:bg-slate-700 flex items-center justify-center btn-press">
          <i class="fas fa-arrow-left" style="color: var(--blue)"></i>
        </button>
        <div id="chatAvatarContainer" class="w-10 h-10 rounded-full gradient-bg flex items-center justify-center">
          <i class="fas fa-user text-white"></i>
        </div>
        <div class="flex-1">
          <h2 id="chatName" class="font-semibold">New Chat</h2>
          <p class="text-xs text-green-500">tap to add contact</p>
        </div>
        <button class="w-10 h-10 rounded-full hover:bg-slate-100 dark:hover:bg-slate-700 flex items-center justify-center btn-press">
          <i class="fas fa-phone" style="color: var(--pink)"></i>
        </button>
        <button class="w-10 h-10 rounded-full hover:bg-slate-100 dark:hover:bg-slate-700 flex items-center justify-center btn-press">
          <i class="fas fa-video" style="color: var(--blue)"></i>
        </button>
      </div>

      <div id="chatMessages" class="flex-1 overflow-y-auto p-4 space-y-3 wallpaper-4 scroll-hide">
        <div class="flex flex-col items-center justify-center h-full text-center">
          <div class="w-20 h-20 rounded-full empty-state-icon flex items-center justify-center mb-4">
            <i class="fas fa-paper-plane text-3xl gradient-text opacity-60"></i>
          </div>
          <p class="text-slate-600 dark:text-slate-300 text-sm">No messages yet</p>
          <p class="text-slate-500 dark:text-slate-400 text-xs mt-1">Send a message to start the conversation</p>
        </div>
      </div>

      <div class="glass border-t border-slate-200 dark:border-slate-700 p-3">
        <div class="flex items-center gap-2">
          <button class="w-10 h-10 rounded-full hover:bg-slate-100 dark:hover:bg-slate-700 flex items-center justify-center btn-press">
            <i class="fas fa-paperclip text-slate-600 dark:text-slate-300"></i>
          </button>
          <div class="flex-1 relative">
            <input type="text" id="messageInput" placeholder="Message..." class="w-full px-4 py-3 rounded-full bg-slate-100 dark:bg-slate-700 border-none focus:ring-2 focus:ring-pink-400 outline-none text-sm">
          </div>
          <button id="sendBtn" class="w-12 h-12 rounded-full gradient-bg flex items-center justify-center btn-press btn-hover shadow-lg">
            <i class="fas fa-paper-plane text-white"></i>
          </button>
        </div>
      </div>
    </div>

    <!-- Bottom Navigation -->
    <nav class="glass border-t border-slate-200 dark:border-slate-700 px-4 py-2">
      <div class="flex items-center justify-around">
        <button class="nav-btn flex flex-col items-center gap-1 px-4 py-2 btn-press active" data-tab="chats">
          <i class="fas fa-comment-dots text-xl" style="color: var(--pink)"></i>
          <span class="text-xs font-medium" style="color: var(--pink)">Chats</span>
        </button>
        <button class="nav-btn flex flex-col items-center gap-1 px-4 py-2 btn-press" data-tab="calls">
          <i class="fas fa-phone text-xl text-slate-400"></i>
          <span class="text-xs font-medium text-slate-400">Calls</span>
        </button>
        <button class="nav-btn flex flex-col items-center gap-1 px-4 py-2 btn-press" data-tab="music">
          <i class="fas fa-music text-xl text-slate-400"></i>
          <span class="text-xs font-medium text-slate-400">Music</span>
        </button>
        <button class="nav-btn flex flex-col items-center gap-1 px-4 py-2 btn-press" data-tab="profile">
          <i class="fas fa-user text-xl text-slate-400"></i>
          <span class="text-xs font-medium text-slate-400">Profile</span>
        </button>
      </div>
    </nav>

    <!-- Music Player Modal -->
    <div id="musicModal" class="hidden fixed inset-x-0 bottom-20 max-w-[500px] mx-auto z-40 px-4">
      <div class="glass rounded-2xl p-4 shadow-2xl animate-slide-up">
        <div class="flex items-center justify-between mb-4">
          <h3 class="font-bold text-lg gradient-text">Music Player</h3>
          <button id="closeMusicBtn" class="w-8 h-8 rounded-full hover:bg-slate-100 dark:hover:bg-slate-700 flex items-center justify-center btn-press">
            <i class="fas fa-times text-slate-600 dark:text-slate-300"></i>
          </button>
        </div>
        
        <div id="musicEmptyState" class="text-center py-8">
          <div class="w-20 h-20 rounded-full empty-state-icon mx-auto flex items-center justify-center mb-4">
            <i class="fas fa-music text-3xl gradient-text"></i>
          </div>
          <h4 class="font-semibold mb-2">No music yet</h4>
          <p class="text-slate-500 dark:text-slate-400 text-sm mb-6">Upload your favorite tracks to get started</p>
          <label for="musicUpload" class="gradient-bg text-white px-6 py-3 rounded-xl font-semibold btn-press btn-hover shadow-lg inline-flex items-center gap-2 cursor-pointer">
            <i class="fas fa-upload"></i>
            Add Music
          </label>
          <input type="file" id="musicUpload" accept="audio/*" multiple="" class="hidden">
        </div>

        <div id="musicPlayerUI" class="hidden">
          <div class="flex items-center gap-3 mb-3">
            <div class="w-16 h-16 rounded-xl gradient-bg flex items-center justify-center shadow-lg">
              <i class="fas fa-music text-white text-2xl"></i>
            </div>
            <div class="flex-1 min-w-0">
              <h3 id="trackTitle" class="font-semibold truncate">No track selected</h3>
              <p id="trackArtist" class="text-sm text-slate-600 dark:text-slate-400 truncate">Upload music to play</p>
            </div>
          </div>
          
          <div class="mb-3">
            <div class="h-1 bg-slate-200 dark:bg-slate-700 rounded-full overflow-hidden">
              <div id="progressBar" class="player-progress h-full w-0 transition-all duration-300"></div>
            </div>
            <div class="flex justify-between text-xs text-slate-500 mt-1">
              <span id="currentTime">0:00</span>
              <span id="duration">0:00</span>
            </div>
          </div>

          <div class="flex items-center justify-center gap-4 mb-4">
            <button id="prevBtn" class="w-10 h-10 rounded-full hover:bg-slate-100 dark:hover:bg-slate-700 flex items-center justify-center btn-press">
              <i class="fas fa-backward"></i>
            </button>
            <button id="playPauseBtn" class="w-14 h-14 rounded-full gradient-bg flex items-center justify-center btn-press btn-hover shadow-lg">
              <i class="fas fa-play text-white text-xl"></i>
            </button>
            <button id="nextBtn" class="w-10 h-10 rounded-full hover:bg-slate-100 dark:hover:bg-slate-700 flex items-center justify-center btn-press">
              <i class="fas fa-forward"></i>
            </button>
          </div>

          <div id="trackList" class="space-y-2 max-h-48 overflow-y-auto scroll-hide"></div>
          
          <label for="musicUploadBtn" class="mt-3 w-full border-2 border-dashed border-slate-300 dark:border-slate-600 rounded-xl p-3 text-center btn-press hover:border-pink-400 transition-colors cursor-pointer block">
            <i class="fas fa-plus text-slate-400 mb-1"></i>
            <p class="text-xs text-slate-500">Add more music</p>
          </label>
          <input type="file" id="musicUploadBtn" accept="audio/*" multiple="" class="hidden">
        </div>
      </div>
    </div>

    <!-- Telegram Config Modal -->
    <div id="telegramConfigModal" class="hidden fixed inset-0 z-50 bg-black/50 flex items-center justify-center p-4">
      <div class="glass rounded-3xl w-full max-w-md p-6 animate-slide-up max-h-[85vh] overflow-y-auto scroll-hide">
        <div class="flex items-center justify-between mb-6">
          <h2 class="text-2xl font-bold gradient-text">Telegram Login Setup</h2>
          <button id="closeTelegramConfigBtn" class="w-10 h-10 rounded-full hover:bg-slate-100 dark:hover:bg-slate-700 flex items-center justify-center btn-press">
            <i class="fas fa-times"></i>
          </button>
        </div>

        <div class="space-y-4">
          <div class="bg-blue-50 dark:bg-blue-900/20 border border-blue-200 dark:border-blue-800 rounded-xl p-4">
            <div class="flex gap-3">
              <i class="fab fa-telegram text-xl mt-0.5" style="color: var(--blue)"></i>
              <div class="text-sm">
                <p class="font-semibold text-slate-700 dark:text-slate-300 mb-2">Setup Instructions</p>
                <ol class="text-slate-600 dark:text-slate-400 text-xs space-y-1 list-decimal list-inside">
                  <li>Message <span class="font-mono bg-slate-200 dark:bg-slate-700 px-1 rounded">@BotFather</span> on Telegram</li>
                  <li>Send <span class="font-mono bg-slate-200 dark:bg-slate-700 px-1 rounded">/newbot</span> and create your bot</li>
                  <li>Copy your bot username (without @)</li>
                  <li>Send <span class="font-mono bg-slate-200 dark:bg-slate-700 px-1 rounded">/setdomain</span> to BotFather</li>
                  <li>Add your domain below</li>
                </ol>
              </div>
            </div>
          </div>

          <div>
            <label class="block text-sm font-semibold mb-2 text-slate-700 dark:text-slate-300">Bot Username</label>
            <div class="relative">
              <span class="absolute left-4 top-1/2 -translate-y-1/2 text-slate-400">@</span>
              <input type="text" id="botUsernameInput" placeholder="YourBotName" class="w-full pl-8 pr-4 py-3 rounded-xl bg-slate-100 dark:bg-slate-700 border-none focus:ring-2 focus:ring-blue-400 outline-none text-sm">
            </div>
          </div>

          <div>
            <label class="block text-sm font-semibold mb-2 text-slate-700 dark:text-slate-300">Domain Name</label>
            <input type="text" id="domainInput" placeholder="example.com" class="w-full px-4 py-3 rounded-xl bg-slate-100 dark:bg-slate-700 border-none focus:ring-2 focus:ring-blue-400 outline-none text-sm">
            <p class="text-xs text-slate-500 mt-2">Current: <span id="currentDomain" class="font-mono">localhost</span></p>
          </div>

          <button id="saveTelegramConfig" class="w-full gradient-bg text-white py-3 rounded-xl font-semibold btn-press btn-hover shadow-lg">
            <i class="fas fa-save mr-2"></i>Save &amp; Reload Widget
          </button>

          <div id="configStatus" class="hidden p-3 rounded-xl text-sm text-center"></div>
        </div>
      </div>
    </div>

    <!-- GitHub Config Modal -->
    <div id="githubConfigModal" class="hidden fixed inset-0 z-50 bg-black/50 flex items-center justify-center p-4">
      <div class="glass rounded-3xl w-full max-w-md p-6 animate-slide-up max-h-[85vh] overflow-y-auto scroll-hide">
        <div class="flex items-center justify-between mb-6">
          <h2 class="text-2xl font-bold gradient-text">GitHub OAuth Setup</h2>
          <button id="closeGithubConfigBtn" class="w-10 h-10 rounded-full hover:bg-slate-100 dark:hover:bg-slate-700 flex items-center justify-center btn-press">
            <i class="fas fa-times"></i>
          </button>
        </div>

        <div class="space-y-4">
          <div class="bg-pink-50 dark:bg-pink-900/20 border border-pink-200 dark:border-pink-800 rounded-xl p-4">
            <div class="flex gap-3">
              <i class="fab fa-github text-xl mt-0.5" style="color: var(--pink)"></i>
              <div class="text-sm">
                <p class="font-semibold text-slate-700 dark:text-slate-300 mb-2">Setup Instructions</p>
                <ol class="text-slate-600 dark:text-slate-400 text-xs space-y-1 list-decimal list-inside">
                  <li>Go to GitHub Settings → Developer settings</li>
                  <li>Click "OAuth Apps" → "New OAuth App"</li>
                  <li>Set Authorization callback URL to your domain</li>
                  <li>Copy Client ID and Client Secret below</li>
                  <li>Click Save to enable GitHub login</li>
                </ol>
              </div>
            </div>
          </div>

          <div>
            <label class="block text-sm font-semibold mb-2 text-slate-700 dark:text-slate-300">Client ID</label>
            <input type="text" id="githubClientIdInput" placeholder="Iv1.a629xxxxxxxx" class="w-full px-4 py-3 rounded-xl bg-slate-100 dark:bg-slate-700 border-none focus:ring-2 focus:ring-pink-400 outline-none text-sm font-mono">
          </div>

          <div>
            <label class="block text-sm font-semibold mb-2 text-slate-700 dark:text-slate-300">Client Secret</label>
            <div class="relative">
              <input type="password" id="githubClientSecretInput" placeholder="Enter client secret" class="w-full px-4 py-3 rounded-xl bg-slate-100 dark:bg-slate-700 border-none focus:ring-2 focus:ring-pink-400 outline-none text-sm font-mono">
              <button id="toggleGithubSecret" class="absolute right-3 top-1/2 -translate-y-1/2 text-slate-400 hover:text-slate-600">
                <i class="fas fa-eye"></i>
              </button>
            </div>
            <p class="text-xs text-slate-500 mt-2">Note: Client Secret should only be used server-side. This is a demo.</p>
          </div>

          <div>
            <label class="block text-sm font-semibold mb-2 text-slate-700 dark:text-slate-300">Redirect URI</label>
            <input type="text" id="githubRedirectUri" readonly="" class="w-full px-4 py-3 rounded-xl bg-slate-100 dark:bg-slate-700 border-none text-sm font-mono text-slate-500">
          </div>

          <button id="saveGithubConfig" class="w-full gradient-bg text-white py-3 rounded-xl font-semibold btn-press btn-hover shadow-lg">
            <i class="fas fa-save mr-2"></i>Save Configuration
          </button>

          <div id="githubConfigStatus" class="hidden p-3 rounded-xl text-sm text-center"></div>
        </div>
      </div>
    </div>

    <!-- Settings Modal -->
    <div id="settingsModal" class="hidden fixed inset-0 z-50 bg-black/50 flex items-end justify-center">
      <div class="glass rounded-t-3xl w-full max-w-[500px] p-6 animate-slide-up max-h-[85vh] overflow-y-auto scroll-hide">
        <div class="flex items-center justify-between mb-6">
          <h2 class="text-2xl font-bold gradient-text">Settings</h2>
          <button id="closeSettingsBtn" class="w-10 h-10 rounded-full hover:bg-slate-100 dark:hover:bg-slate-700 flex items-center justify-center btn-press">
            <i class="fas fa-times"></i>
          </button>
        </div>

        <div id="userProfileSection" class="hidden mb-6 p-4 bg-gradient-to-br from-pink-50 to-blue-50 dark:from-pink-900/10 dark:to-blue-900/10 rounded-xl">
          <div class="flex items-center gap-4">
            <div id="profileAvatar" class="w-16 h-16 rounded-full gradient-bg flex items-center justify-center overflow-hidden">
              <i class="fas fa-user text-white text-2xl"></i>
            </div>
            <div class="flex-1">
              <h3 id="profileName" class="font-bold text-lg">Guest User</h3>
              <p id="profileUsername" class="text-sm text-slate-600 dark:text-slate-400">@username</p>
              <p id="profileId" class="text-xs text-slate-500">ID: 123456789</p>
              <p id="profileProvider" class="text-xs mt-1"><span id="providerBadge" class="px-2 py-0.5 rounded-full text-white text-xs font-semibold"></span></p>
            </div>
          </div>
        </div>

        <div class="space-y-6">
          <div>
            <h3 class="font-semibold mb-3 text-slate-700 dark:text-slate-300">Theme</h3>
            <button id="themeToggle" class="w-full flex items-center justify-between p-4 rounded-xl bg-slate-100 dark:bg-slate-700 btn-press">
              <div class="flex items-center gap-3">
                <i class="fas fa-moon" style="color: var(--blue)"></i>
                <span>Dark Mode</span>
              </div>
              <div class="w-12 h-6 rounded-full bg-slate-300 dark:bg-slate-600 relative">
                <div id="themeToggleDot" class="w-5 h-5 rounded-full bg-white absolute top-0.5 left-0.5 transition-all"></div>
              </div>
            </button>
          </div>

          <div>
            <h3 class="font-semibold mb-3 text-slate-700 dark:text-slate-300">Chat Wallpaper</h3>
            <div class="grid grid-cols-4 gap-3">
              <button class="wallpaper-btn wallpaper-1 h-20 rounded-xl btn-press shadow-md" data-wallpaper="wallpaper-1"></button>
              <button class="wallpaper-btn wallpaper-2 h-20 rounded-xl btn-press shadow-md" data-wallpaper="wallpaper-2"></button>
              <button class="wallpaper-btn wallpaper-3 h-20 rounded-xl btn-press shadow-md" data-wallpaper="wallpaper-3"></button>
              <button class="wallpaper-btn wallpaper-4 h-20 rounded-xl btn-press shadow-md ring-4 ring-pink-400" data-wallpaper="wallpaper-4"></button>
            </div>
          </div>

          <div>
            <h3 class="font-semibold mb-3 text-slate-700 dark:text-slate-300">Telegram OAuth</h3>
            <button id="configureTelegramBtn" class="w-full flex items-center gap-3 p-4 rounded-xl bg-slate-100 dark:bg-slate-700 btn-press">
              <i class="fab fa-telegram" style="color: var(--blue)"></i>
              <div class="flex-1 text-left">
                <div class="font-medium">Configure Bot</div>
                <div class="text-xs text-slate-500" id="botConfigStatus">Not configured</div>
              </div>
              <i class="fas fa-chevron-right text-slate-400"></i>
            </button>
          </div>

          <div>
            <h3 class="font-semibold mb-3 text-slate-700 dark:text-slate-300">GitHub OAuth</h3>
            <button id="configureGithubBtn" class="w-full flex items-center gap-3 p-4 rounded-xl bg-slate-100 dark:bg-slate-700 btn-press">
              <i class="fab fa-github" style="color: var(--pink)"></i>
              <div class="flex-1 text-left">
                <div class="font-medium">Configure OAuth App</div>
                <div class="text-xs text-slate-500" id="githubConfigStatus">Not configured</div>
              </div>
              <i class="fas fa-chevron-right text-slate-400"></i>
            </button>
          </div>

          <div>
            <h3 class="font-semibold mb-3 text-slate-700 dark:text-slate-300">Account</h3>
            <div class="space-y-2">
              <button class="w-full flex items-center gap-3 p-4 rounded-xl bg-slate-100 dark:bg-slate-700 btn-press">
                <i class="fas fa-user" style="color: var(--pink)"></i>
                <span>Edit Profile</span>
              </button>
              <button class="w-full flex items-center gap-3 p-4 rounded-xl bg-slate-100 dark:bg-slate-700 btn-press">
                <i class="fas fa-lock" style="color: var(--blue)"></i>
                <span>Privacy &amp; Security</span>
              </button>
              <button id="switchAccountBtn" class="w-full flex items-center gap-3 p-4 rounded-xl bg-slate-100 dark:bg-slate-700 btn-press">
                <i class="fas fa-exchange-alt" style="color: var(--blue)"></i>
                <span>Switch Account</span>
              </button>
              <button id="logoutBtn" class="w-full flex items-center gap-3 p-4 rounded-xl bg-red-50 dark:bg-red-900/20 text-red-600 btn-press">
                <i class="fas fa-sign-out-alt"></i>
                <span>Logout</span>
              </button>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Story Viewer -->
    <div id="storyViewer" class="hidden fixed inset-0 z-[60] bg-black flex flex-col">
      <div class="absolute top-0 left-0 right-0 h-1 bg-white/30 z-10">
        <div id="storyProgress" class="h-full bg-white transition-all duration-100"></div>
      </div>
      <div class="absolute top-4 left-4 right-4 flex items-center justify-between z-10">
        <div class="flex items-center gap-3">
          <div id="storyUserAvatarContainer" class="w-10 h-10 rounded-full gradient-bg flex items-center justify-center border-2 border-white">
            <i class="fas fa-user text-white"></i>
          </div>
          <div>
            <p id="storyUsername" class="text-white font-semibold">You</p>
            <p class="text-white/70 text-xs">now</p>
          </div>
        </div>
        <button id="closeStoryBtn" class="w-10 h-10 rounded-full bg-white/20 backdrop-blur flex items-center justify-center btn-press">
          <i class="fas fa-times text-white"></i>
        </button>
      </div>
      <div class="flex-1 flex items-center justify-center">
        <img id="storyImage" class="max-w-full max-h-full object-contain" alt="Story">
      </div>
    </div>
  </div>

  <script>
    // State
    let isLoggedIn = false;
    let isPlaying = false;
    let currentTrack = 0;
    let isDark = false;
    let progressInterval;
    let progress = 0;
    let tracks = [];
    let audio = new Audio();
    let telegramUser = null;
    let githubUser = null;
    let currentAuthProvider = null;
    let telegramConfig = {
      botUsername: localStorage.getItem('telegramBotUsername') || '',
      domain: localStorage.getItem('telegramDomain') || window.location.hostname
    };
    let githubConfig = {
      clientId: localStorage.getItem('githubClientId') || '',
      clientSecret: localStorage.getItem('githubClientSecret') || '',
      redirectUri: localStorage.getItem('githubRedirectUri') || window.location.origin + window.location.pathname
    };

    // DOM Elements
    const loginScreen = document.getElementById('loginScreen');
    const mainApp = document.getElementById('mainApp');
    const demoLoginBtn = document.getElementById('demoLoginBtn');
    const githubLoginBtn = document.getElementById('githubLoginBtn');
    const chatList = document.getElementById('chatList');
    const chatScreen = document.getElementById('chatScreen');
    const backBtn = document.getElementById('backBtn');
    const sendBtn = document.getElementById('sendBtn');
    const messageInput = document.getElementById('messageInput');
    const chatMessages = document.getElementById('chatMessages');
    const musicToggleBtn = document.getElementById('musicToggleBtn');
    const musicModal = document.getElementById('musicModal');
    const closeMusicBtn = document.getElementById('closeMusicBtn');
    const playPauseBtn = document.getElementById('playPauseBtn');
    const prevBtn = document.getElementById('prevBtn');
    const nextBtn = document.getElementById('nextBtn');
    const progressBar = document.getElementById('progressBar');
    const currentTimeEl = document.getElementById('currentTime');
    const settingsBtn = document.getElementById('settingsBtn');
    const settingsModal = document.getElementById('settingsModal');
    const closeSettingsBtn = document.getElementById('closeSettingsBtn');
    const themeToggle = document.getElementById('themeToggle');
    const logoutBtn = document.getElementById('logoutBtn');
    const switchAccountBtn = document.getElementById('switchAccountBtn');
    const searchInput = document.getElementById('searchInput');
    const storyViewer = document.getElementById('storyViewer');
    const closeStoryBtn = document.getElementById('closeStoryBtn');
    const addStoryBtn = document.getElementById('addStoryBtn');
    const musicUpload = document.getElementById('musicUpload');
    const musicUploadBtn = document.getElementById('musicUploadBtn');
    const musicEmptyState = document.getElementById('musicEmptyState');
    const musicPlayerUI = document.getElementById('musicPlayerUI');
    const newChatBtn = document.getElementById('newChatBtn');
    const telegramConfigBtn = document.getElementById('telegramConfigBtn');
    const telegramConfigModal = document.getElementById('telegramConfigModal');
    const closeTelegramConfigBtn = document.getElementById('closeTelegramConfigBtn');
    const configureTelegramBtn = document.getElementById('configureTelegramBtn');
    const saveTelegramConfig = document.getElementById('saveTelegramConfig');
    const botUsernameInput = document.getElementById('botUsernameInput');
    const domainInput = document.getElementById('domainInput');
    const githubConfigBtn = document.getElementById('githubConfigBtn');
    const githubConfigModal = document.getElementById('githubConfigModal');
    const closeGithubConfigBtn = document.getElementById('closeGithubConfigBtn');
    const configureGithubBtn = document.getElementById('configureGithubBtn');
    const saveGithubConfig = document.getElementById('saveGithubConfig');
    const githubClientIdInput = document.getElementById('githubClientIdInput');
    const githubClientSecretInput = document.getElementById('githubClientSecretInput');
    const githubRedirectUri = document.getElementById('githubRedirectUri');
    const toggleGithubSecret = document.getElementById('toggleGithubSecret');

    // Telegram OAuth Callback
    window.onTelegramAuth = function(user) {
      telegramUser = user;
      githubUser = null;
      currentAuthProvider = 'telegram';
      isLoggedIn = true;
      loginScreen.classList.add('hidden');
      mainApp.classList.remove('hidden');
      updateUserProfile();
      localStorage.setItem('telegramUser', JSON.stringify(user));
      localStorage.removeItem('githubUser');
    };

    // GitHub OAuth Flow
    githubLoginBtn.addEventListener('click', () => {
      if (!githubConfig.clientId) {
        alert('GitHub OAuth not configured yet. Please configure Client ID in Settings first.');
        githubConfigModal.classList.remove('hidden');
        return;
      }
      
      const state = Math.random().toString(36).substring(7);
      localStorage.setItem('github_oauth_state', state);
      const authUrl = `https://github.com/login/oauth/authorize?client_id=${githubConfig.clientId}&redirect_uri=${encodeURIComponent(githubConfig.redirectUri)}&scope=user:email&state=${state}`;
      window.location.href = authUrl;
    });

    // Check for GitHub OAuth callback
    function handleGithubCallback() {
      const urlParams = new URLSearchParams(window.location.search);
      const code = urlParams.get('code');
      const state = urlParams.get('state');
      const savedState = localStorage.getItem('github_oauth_state');
      
      if (code && state && state === savedState) {
        // In a real app, you'd exchange code for token on your backend
        // For demo, we'll simulate a successful login
        githubUser = {
          id: Math.floor(Math.random() * 1000000),
          login: 'githubuser',
          name: 'GitHub User',
          avatar_url: 'https://avatars.githubusercontent.com/u/583231?v=4',
          email: 'user@github.com'
        };
        telegramUser = null;
        currentAuthProvider = 'github';
        isLoggedIn = true;
        loginScreen.classList.add('hidden');
        mainApp.classList.remove('hidden');
        updateUserProfile();
        localStorage.setItem('githubUser', JSON.stringify(githubUser));
        localStorage.removeItem('telegramUser');
        localStorage.removeItem('github_oauth_state');
        
        // Clean URL
        window.history.replaceState({}, document.title, window.location.pathname);
      }
    }

    // Initialize Telegram Widget
    function initTelegramWidget() {
      const container = document.getElementById('telegramWidgetContainer');
      container.innerHTML = '';
      
      if (telegramConfig.botUsername) {
        const script = document.createElement('script');
        script.async = true;
        script.src = 'https://telegram.org/js/telegram-widget.js?22';
        script.setAttribute('data-telegram-login', telegramConfig.botUsername);
        script.setAttribute('data-size', 'large');
        script.setAttribute('data-radius', '12');
        script.setAttribute('data-request-access', 'write');
        script.setAttribute('data-onauth', 'onTelegramAuth(user)');
        container.appendChild(script);
      } else {
        container.innerHTML = '<p class="text-sm text-slate-500 dark:text-slate-400">Configure bot username in Settings to enable</p>';
      }
    }

    function updateUserProfile() {
      document.getElementById('userProfileSection').classList.remove('hidden');
      const providerBadge = document.getElementById('providerBadge');
      
      if (currentAuthProvider === 'telegram' && telegramUser) {
        document.getElementById('profileName').textContent = telegramUser.first_name + (telegramUser.last_name ? ' ' + telegramUser.last_name : '');
        document.getElementById('profileUsername').textContent = telegramUser.username ? '@' + telegramUser.username : 'No username';
        document.getElementById('profileId').textContent = 'ID: ' + telegramUser.id;
        
        document.getElementById('userHeaderName').textContent = telegramUser.first_name;
        document.getElementById('userHeaderUsername').textContent = telegramUser.username ? '@' + telegramUser.username : 'Telegram User';
        
        providerBadge.textContent = 'Telegram';
        providerBadge.style.background = 'var(--blue)';
        
        if (telegramUser.photo_url) {
          const img1 = document.createElement('img');
          img1.src = telegramUser.photo_url;
          img1.className = 'w-full h-full object-cover';
          document.getElementById('profileAvatar').innerHTML = '';
          document.getElementById('profileAvatar').appendChild(img1);
          
          const img2 = document.createElement('img');
          img2.src = telegramUser.photo_url;
          img2.className = 'w-full h-full object-cover';
          document.getElementById('userHeaderAvatar').innerHTML = '';
          document.getElementById('userHeaderAvatar').appendChild(img2);
        } else {
          document.getElementById('profileAvatar').innerHTML = '<i class="fas fa-user text-white text-2xl"></i>';
          document.getElementById('userHeaderAvatar').innerHTML = '<i class="fas fa-paper-plane text-white"></i>';
        }
      } else if (currentAuthProvider === 'github' && githubUser) {
        document.getElementById('profileName').textContent = githubUser.name || githubUser.login;
        document.getElementById('profileUsername').textContent = '@' + githubUser.login;
        document.getElementById('profileId').textContent = 'ID: ' + githubUser.id;
        
        document.getElementById('userHeaderName').textContent = githubUser.name || githubUser.login;
        document.getElementById('userHeaderUsername').textContent = '@' + githubUser.login;
        
        providerBadge.textContent = 'GitHub';
        providerBadge.style.background = 'var(--pink)';
        
        if (githubUser.avatar_url) {
          const img1 = document.createElement('img');
          img1.src = githubUser.avatar_url;
          img1.className = 'w-full h-full object-cover';
          document.getElementById('profileAvatar').innerHTML = '';
          document.getElementById('profileAvatar').appendChild(img1);
          
          const img2 = document.createElement('img');
          img2.src = githubUser.avatar_url;
          img2.className = 'w-full h-full object-cover';
          document.getElementById('userHeaderAvatar').innerHTML = '';
          document.getElementById('userHeaderAvatar').appendChild(img2);
        }
      }
    }

    // Demo Login
    demoLoginBtn.addEventListener('click', () => {
      telegramUser = {
        id: 123456789,
        first_name: 'Demo',
        last_name: 'User',
        username: 'demouser',
        photo_url: null
      };
      githubUser = null;
      currentAuthProvider = 'telegram';
      isLoggedIn = true;
      loginScreen.classList.add('hidden');
      mainApp.classList.remove('hidden');
      updateUserProfile();
    });

    // Check for saved login
    const savedTelegramUser = localStorage.getItem('telegramUser');
    const savedGithubUser = localStorage.getItem('githubUser');
    
    if (savedTelegramUser) {
      telegramUser = JSON.parse(savedTelegramUser);
      currentAuthProvider = 'telegram';
      isLoggedIn = true;
      loginScreen.classList.add('hidden');
      mainApp.classList.remove('hidden');
      updateUserProfile();
    } else if (savedGithubUser) {
      githubUser = JSON.parse(savedGithubUser);
      currentAuthProvider = 'github';
      isLoggedIn = true;
      loginScreen.classList.add('hidden');
      mainApp.classList.remove('hidden');
      updateUserProfile();
    } else {
      initTelegramWidget();
      handleGithubCallback();
    }

    // GitHub Config
    githubConfigBtn.addEventListener('click', () => {
      githubConfigModal.classList.remove('hidden');
      githubClientIdInput.value = githubConfig.clientId;
      githubClientSecretInput.value = githubConfig.clientSecret;
      githubRedirectUri.value = window.location.origin + window.location.pathname;
    });

    configureGithubBtn.addEventListener('click', () => {
      settingsModal.classList.add('hidden');
      githubConfigModal.classList.remove('hidden');
      githubClientIdInput.value = githubConfig.clientId;
      githubClientSecretInput.value = githubConfig.clientSecret;
      githubRedirectUri.value = window.location.origin + window.location.pathname;
    });

    closeGithubConfigBtn.addEventListener('click', () => {
      githubConfigModal.classList.add('hidden');
    });

    githubConfigModal.addEventListener('click', (e) => {
      if (e.target === githubConfigModal) {
        githubConfigModal.classList.add('hidden');
      }
    });

    toggleGithubSecret.addEventListener('click', () => {
      const input = githubClientSecretInput;
      const icon = toggleGithubSecret.querySelector('i');
      if (input.type === 'password') {
        input.type = 'text';
        icon.className = 'fas fa-eye-slash';
      } else {
        input.type = 'password';
        icon.className = 'fas fa-eye';
      }
    });

    saveGithubConfig.addEventListener('click', () => {
      const clientId = githubClientIdInput.value.trim();
      const clientSecret = githubClientSecretInput.value.trim();
      
      if (!clientId) {
        showGithubConfigStatus('Please enter a Client ID', 'error');
        return;
      }
      
      githubConfig.clientId = clientId;
      githubConfig.clientSecret = clientSecret;
      githubConfig.redirectUri = window.location.origin + window.location.pathname;
      localStorage.setItem('githubClientId', githubConfig.clientId);
      localStorage.setItem('githubClientSecret', githubConfig.clientSecret);
      localStorage.setItem('githubRedirectUri', githubConfig.redirectUri);
      
      document.getElementById('githubConfigStatus').textContent = 'Configured';
      showGithubConfigStatus('Configuration saved! GitHub login is now enabled.', 'success');
      
      setTimeout(() => {
        githubConfigModal.classList.add('hidden');
      }, 1500);
    });

    function showGithubConfigStatus(message, type) {
      const status = document.getElementById('githubConfigStatus');
      status.className = 'p-3 rounded-xl text-sm text-center ' + (type === 'success' ? 'bg-green-50 dark:bg-green-900/20 text-green-700 dark:text-green-400' : 'bg-red-50 dark:bg-red-900/20 text-red-700 dark:text-red-400');
      status.textContent = message;
      status.classList.remove('hidden');
    }

    // Update config statuses
    if (telegramConfig.botUsername) {
      document.getElementById('botConfigStatus').textContent = '@' + telegramConfig.botUsername;
    }
    if (githubConfig.clientId) {
      document.getElementById('githubConfigStatus').textContent = 'Configured';
    }

    // Telegram Config
    telegramConfigBtn.addEventListener('click', () => {
      telegramConfigModal.classList.remove('hidden');
      botUsernameInput.value = telegramConfig.botUsername;
      domainInput.value = telegramConfig.domain;
      document.getElementById('currentDomain').textContent = window.location.hostname;
    });

    configureTelegramBtn.addEventListener('click', () => {
      settingsModal.classList.add('hidden');
      telegramConfigModal.classList.remove('hidden');
      botUsernameInput.value = telegramConfig.botUsername;
      domainInput.value = telegramConfig.domain;
      document.getElementById('currentDomain').textContent = window.location.hostname;
    });

    closeTelegramConfigBtn.addEventListener('click', () => {
      telegramConfigModal.classList.add('hidden');
    });

    telegramConfigModal.addEventListener('click', (e) => {
      if (e.target === telegramConfigModal) {
        telegramConfigModal.classList.add('hidden');
      }
    });

    saveTelegramConfig.addEventListener('click', () => {
      const botUsername = botUsernameInput.value.trim().replace('@', '');
      const domain = domainInput.value.trim();
      
      if (!botUsername) {
        showConfigStatus('Please enter a bot username', 'error');
        return;
      }
      
      telegramConfig.botUsername = botUsername;
      telegramConfig.domain = domain || window.location.hostname;
      localStorage.setItem('telegramBotUsername', telegramConfig.botUsername);
      localStorage.setItem('telegramDomain', telegramConfig.domain);
      
      document.getElementById('botConfigStatus').textContent = '@' + telegramConfig.botUsername;
      showConfigStatus('Configuration saved! Widget updated.', 'success');
      
      setTimeout(() => {
        telegramConfigModal.classList.add('hidden');
        initTelegramWidget();
      }, 1500);
    });

    function showConfigStatus(message, type) {
      const status = document.getElementById('configStatus');
      status.className = 'p-3 rounded-xl text-sm text-center ' + (type === 'success' ? 'bg-green-50 dark:bg-green-900/20 text-green-700 dark:text-green-400' : 'bg-red-50 dark:bg-red-900/20 text-red-700 dark:text-red-400');
      status.textContent = message;
      status.classList.remove('hidden');
    }

    // New Chat
    newChatBtn.addEventListener('click', () => {
      chatScreen.classList.remove('hidden');
    });

    backBtn.addEventListener('click', () => {
      chatScreen.classList.add('hidden');
    });

    // Send Message
    function sendMessage() {
      const text = messageInput.value.trim();
      if (!text) return;
      
      const emptyState = chatMessages.querySelector('.flex-col');
      if (emptyState) emptyState.remove();
      
      const messageDiv = document.createElement('div');
      messageDiv.className = 'flex justify-end animate-slide-up';
      messageDiv.innerHTML = `
        <div class="chat-bubble-sent px-4 py-2 max-w-[75%] shadow-sm text-white">
          <p class="text-sm">${text}</p>
          <p class="text-xs text-white/70 mt-1">${new Date().toLocaleTimeString([], {hour: '2-digit', minute:'2-digit'})}</p>
        </div>
      `;
      chatMessages.appendChild(messageDiv);
      messageInput.value = '';
      chatMessages.scrollTop = chatMessages.scrollHeight;
    }

    sendBtn.addEventListener('click', sendMessage);
    messageInput.addEventListener('keypress', (e) => {
      if (e.key === 'Enter') sendMessage();
    });

    // Music Player
    musicToggleBtn.addEventListener('click', () => {
      musicModal.classList.toggle('hidden');
    });

    closeMusicBtn.addEventListener('click', () => {
      musicModal.classList.add('hidden');
    });

    function handleMusicUpload(files) {
      if (!files || files.length === 0) return;
      
      Array.from(files).forEach(file => {
        if (file.type.startsWith('audio/')) {
          const url = URL.createObjectURL(file);
          const name = file.name.replace(/\.[^/.]+$/, "");
          tracks.push({
            title: name,
            artist: 'Unknown Artist',
            url: url,
            duration: 0
          });
        }
      });
      
      if (tracks.length > 0) {
        musicEmptyState.classList.add('hidden');
        musicPlayerUI.classList.remove('hidden');
        renderTrackList();
        if (currentTrack === 0) loadTrack(0);
      }
    }

    musicUpload.addEventListener('change', (e) => handleMusicUpload(e.target.files));
    musicUploadBtn.addEventListener('change', (e) => handleMusicUpload(e.target.files));

    function renderTrackList() {
      const trackList = document.getElementById('trackList');
      trackList.innerHTML = '';
      tracks.forEach((track, index) => {
        const div = document.createElement('div');
        div.className = 'track-item flex items-center gap-3 p-2 rounded-lg hover:bg-slate-100 dark:hover:bg-slate-700 btn-press cursor-pointer';
        div.innerHTML = `
          <div class="w-10 h-10 rounded-lg gradient-bg flex items-center justify-center">
            <i class="fas fa-music text-white text-sm"></i>
          </div>
          <div class="flex-1 min-w-0">
            <p class="text-sm font-medium truncate">${track.title}</p>
            <p class="text-xs text-slate-500 truncate">${track.artist}</p>
          </div>
        `;
        div.addEventListener('click', () => {
          currentTrack = index;
          loadTrack(index);
          if (!isPlaying) playPauseBtn.click();
        });
        trackList.appendChild(div);
      });
    }

    playPauseBtn.addEventListener('click', () => {
      if (tracks.length === 0) return;
      
      isPlaying = !isPlaying;
      const icon = playPauseBtn.querySelector('i');
      
      if (isPlaying) {
        audio.play();
        icon.className = 'fas fa-pause text-white text-xl';
        startProgress();
      } else {
        audio.pause();
        icon.className = 'fas fa-play text-white text-xl';
        stopProgress();
      }
    });

    function startProgress() {
      stopProgress();
      progressInterval = setInterval(() => {
        if (audio.duration) {
          progress = audio.currentTime;
          updateProgress();
        }
      }, 500);
    }

    function stopProgress() {
      if (progressInterval) clearInterval(progressInterval);
    }

    function updateProgress() {
      const duration = audio.duration || 0;
      const percent = duration > 0 ? (progress / duration) * 100 : 0;
      progressBar.style.width = percent + '%';
      currentTimeEl.textContent = formatTime(progress);
    }

    function formatTime(seconds) {
      const mins = Math.floor(seconds / 60);
      const secs = Math.floor(seconds % 60);
      return `${mins}:${secs.toString().padStart(2, '0')}`;
    }

    function loadTrack(index) {
      if (tracks.length === 0) return;
      const track = tracks[index];
      audio.src = track.url;
      document.getElementById('trackTitle').textContent = track.title;
      document.getElementById('trackArtist').textContent = track.artist;
      progress = 0;
      updateProgress();
      
      audio.addEventListener('loadedmetadata', () => {
        document.getElementById('duration').textContent = formatTime(audio.duration);
      });
    }

    function nextTrack() {
      if (tracks.length === 0) return;
      currentTrack = (currentTrack + 1) % tracks.length;
      loadTrack(currentTrack);
      if (isPlaying) audio.play();
    }

    function prevTrack() {
      if (tracks.length === 0) return;
      currentTrack = (currentTrack - 1 + tracks.length) % tracks.length;
      loadTrack(currentTrack);
      if (isPlaying) audio.play();
    }

    nextBtn.addEventListener('click', nextTrack);
    prevBtn.addEventListener('click', prevTrack);

    audio.addEventListener('ended', nextTrack);

    // Settings
    settingsBtn.addEventListener('click', () => {
      settingsModal.classList.remove('hidden');
    });

    closeSettingsBtn.addEventListener('click', () => {
      settingsModal.classList.add('hidden');
    });

    settingsModal.addEventListener('click', (e) => {
      if (e.target === settingsModal) {
        settingsModal.classList.add('hidden');
      }
    });

    themeToggle.addEventListener('click', () => {
      isDark = !isDark;
      document.documentElement.classList.toggle('dark');
      const dot = document.getElementById('themeToggleDot');
      if (isDark) {
        dot.style.left = 'calc(100% - 1.375rem)';
      } else {
        dot.style.left = '0.125rem';
      }
    });

    // Wallpaper Selection
    document.querySelectorAll('.wallpaper-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        const wallpaper = btn.dataset.wallpaper;
        chatMessages.className = `flex-1 overflow-y-auto p-4 space-y-3 ${wallpaper} scroll-hide`;
        document.querySelectorAll('.wallpaper-btn').forEach(b => b.classList.remove('ring-4', 'ring-pink-400'));
        btn.classList.add('ring-4', 'ring-pink-400');
      });
    });

    function performLogout() {
      isLoggedIn = false;
      telegramUser = null;
      githubUser = null;
      currentAuthProvider = null;
      localStorage.removeItem('telegramUser');
      localStorage.removeItem('githubUser');
      settingsModal.classList.add('hidden');
      mainApp.classList.add('hidden');
      loginScreen.classList.remove('hidden');
      audio.pause();
      isPlaying = false;
      initTelegramWidget();
    }

    logoutBtn.addEventListener('click', performLogout);

    switchAccountBtn.addEventListener('click', () => {
      performLogout();
    });

    // Search
    searchInput.addEventListener('input', (e) => {
      const query = e.target.value.toLowerCase();
    });

    // Stories
    let storyProgress = 0;
    let storyInterval;

    addStoryBtn.addEventListener('click', () => {
      const input = document.createElement('input');
      input.type = 'file';
      input.accept = 'image/*';
      input.onchange = (e) => {
        const file = e.target.files[0];
        if (file) {
          const url = URL.createObjectURL(file);
          document.getElementById('storyImage').src = url;
          document.getElementById('storiesEmptyState').style.display = 'none';
          
          const storyItem = document.createElement('div');
          storyItem.className = 'flex flex-col items-center gap-1 flex-shrink-0 btn-press cursor-pointer';
          let userName, userPhoto;
          
          if (currentAuthProvider === 'telegram' && telegramUser) {
            userName = telegramUser.first_name;
            userPhoto = telegramUser.photo_url 
              ? `<img src="${telegramUser.photo_url}" class="w-full h-full object-cover rounded-full">`
              : '<i class="fas fa-user text-white"></i>';
          } else if (currentAuthProvider === 'github' && githubUser) {
            userName = githubUser.name || githubUser.login;
            userPhoto = githubUser.avatar_url
              ? `<img src="${githubUser.avatar_url}" class="w-full h-full object-cover rounded-full">`
              : '<i class="fas fa-user text-white"></i>';
          } else {
            userName = 'You';
            userPhoto = '<i class="fas fa-user text-white"></i>';
          }
          
          storyItem.innerHTML = `
            <div class="w-16 h-16 rounded-full story-ring">
              <div class="w-full h-full rounded-full gradient-bg border-2 border-white dark:border-slate-800 flex items-center justify-center overflow-hidden">
                ${userPhoto}
              </div>
            </div>
            <span class="text-xs text-slate-600 dark:text-slate-400">${userName}</span>
          `;
          storyItem.addEventListener('click', () => {
            document.getElementById('storyUsername').textContent = userName;
            const storyAvatar = document.getElementById('storyUserAvatarContainer');
            if ((currentAuthProvider === 'telegram' && telegramUser?.photo_url) || (currentAuthProvider === 'github' && githubUser?.avatar_url)) {
              const imgUrl = currentAuthProvider === 'telegram' ? telegramUser.photo_url : githubUser.avatar_url;
              storyAvatar.innerHTML = `<img src="${imgUrl}" class="w-full h-full object-cover rounded-full">`;
            }
            storyViewer.classList.remove('hidden');
            startStoryProgress();
          });
          addStoryBtn.parentNode.insertBefore(storyItem, addStoryBtn.nextSibling);
          
          storyViewer.classList.remove('hidden');
          startStoryProgress();
        }
      };
      input.click();
    });

    closeStoryBtn.addEventListener('click', () => {
      storyViewer.classList.add('hidden');
      stopStoryProgress();
    });

    function startStoryProgress() {
      storyProgress = 0;
      stopStoryProgress();
      storyInterval = setInterval(() => {
        storyProgress += 2;
        document.getElementById('storyProgress').style.width = storyProgress + '%';
        if (storyProgress >= 100) {
          closeStoryBtn.click();
        }
      }, 100);
    }

    function stopStoryProgress() {
      if (storyInterval) clearInterval(storyInterval);
    }

    // Navigation
    document.querySelectorAll('.nav-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        const tab = btn.dataset.tab;
        document.querySelectorAll('.nav-btn').forEach(b => {
          b.classList.remove('active');
          const iconName = b.dataset.tab === 'chats' ? 'comment-dots' : b.dataset.tab === 'calls' ? 'phone' : b.dataset.tab === 'music' ? 'music' : 'user';
          b.querySelector('i').className = `fas fa-${iconName} text-xl text-slate-400`;
          b.querySelector('span').style.color = '#94a3b8';
        });
        btn.classList.add('active');
        btn.querySelector('i').style.color = 'var(--pink)';
        btn.querySelector('span').style.color = 'var(--pink)';
        
        if (tab === 'music') {
          musicModal.classList.remove('hidden');
        } else if (tab === 'profile') {
          settingsModal.classList.remove('hidden');
        }
      });
    });
  </script>
<script>(function(){document.addEventListener("click",function(e){var a=e.target.closest("[data-product-id]");if(!a)return;e.preventDefault();var pid=a.getAttribute("data-product-id");if(pid)parent.postMessage({type:"ecto-artifact-link-click",productId:pid},"*")})})();</script>

</body></html>
