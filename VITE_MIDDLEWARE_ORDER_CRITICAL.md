# 🔴 CRITICAL: Vite Middleware Order - DO NOT CHANGE

## Problem
If `setupVite()` is called AFTER `server.listen()`, the Replit preview will show a BLANK page.

This happened because:
1. Requests arrive at the server
2. Vite middleware hasn't been registered yet
3. API routes match first and block Vite
4. Frontend never gets served

## Solution
**Vite middleware MUST be registered BEFORE server.listen() in server/index.ts**

## Current Correct Order (DO NOT CHANGE)
```typescript
// 1. Setup all routes
const server = await registerRoutes(app);

// 2. Setup Sentry error handler
setupSentryErrorHandler(app);

// ✅ 3. Setup Vite BEFORE server.listen()
if (app.get("env") === "development") {
  await setupVite(app, server);  // MUST be HERE
} else {
  serveStatic(app);
}

// 4. NOW listen
server.listen({ port: 5000, host: "0.0.0.0" }, () => {
  // initialization code
});
```

## Wrong Order (BREAKS PREVIEW)
```typescript
// ❌ WRONG - Vite setup AFTER server.listen()
server.listen({ port: 5000, host: "0.0.0.0" }, () => {
  setupVite(app, server);  // TOO LATE!
});
```

## Files to Check
- `server/index.ts` - Main server file
- `server/vite.ts` - Vite setup configuration
- `vite.config.ts` - Vite frontend config

## Key Configurations (ALSO CRITICAL)
In `vite.config.ts`:
```typescript
server: {
  host: "0.0.0.0",           // ✅ Must be 0.0.0.0
  allowedHosts: ['all'],     // ✅ Must be 'all'
  hmr: { /* Replit config */ } // ✅ Must handle Replit domain
}
```

## Testing
After changes:
```bash
npm run dev
# Or: bash start.sh
```

Go to Replit webview preview - it should show the React app, not blank.

---
**Last Updated:** 2025-12-18
**Status:** ✅ FIXED - Vite registered before server.listen()
