# Stellar Auth – Web2 Style Login

Bring the simplicity of "Login with Google" to Stellar dApps. A drop-in authentication component powered by SEP-10 that removes friction for both developers and users.

## Why Stellar Auth?

Building authentication for blockchain apps is hard. Users struggle with wallet connections, signing flows, and session management. Developers spend weeks implementing what should take minutes.

Stellar Auth solves this. One component, one line of code, and you're done.

## Features

### 🔐 Drop-in Login Component

Add blockchain authentication to your app as easily as adding a Google login button. No complex setup, no wallet connection headaches.

### 🎯 Works Like "Login with Google"

Familiar UX that users already understand. Click, sign, done. No crypto knowledge required.

### ✍️ Handles Signing Flow

Complete SEP-10 implementation under the hood. Challenge-response authentication, signature verification, and token management—all handled automatically.

### 🔄 Session Management

Built-in session handling with automatic token refresh, secure storage, and logout functionality. Just works.

## Quick Start

### Installation

```bash
npm install stellar-auth
```

### Basic Usage

```jsx
import { StellarAuth } from "stellar-auth";

function App() {
  return (
    <StellarAuth
      onLogin={(user) => console.log("Logged in:", user)}
      onLogout={() => console.log("Logged out")}
    />
  );
}
```

That's it. Seriously.

## Usage Examples

### React

```jsx
import { StellarAuth, useStellarAuth } from "stellar-auth";

function MyApp() {
  const { user, isAuthenticated, logout } = useStellarAuth();

  return (
    <div>
      {!isAuthenticated ? (
        <StellarAuth
          network="mainnet"
          onLogin={(user) => {
            console.log("Welcome:", user.publicKey);
          }}
        />
      ) : (
        <div>
          <p>Welcome, {user.publicKey}</p>
          <button onClick={logout}>Logout</button>
        </div>
      )}
    </div>
  );
}
```

### Vue

```vue
<template>
  <div>
    <StellarAuth v-if="!isAuthenticated" @login="handleLogin" />
    <div v-else>
      <p>Welcome, {{ user.publicKey }}</p>
      <button @click="logout">Logout</button>
    </div>
  </div>
</template>

<script>
import { StellarAuth } from "stellar-auth/vue";

export default {
  components: { StellarAuth },
  data() {
    return {
      user: null,
      isAuthenticated: false,
    };
  },
  methods: {
    handleLogin(user) {
      this.user = user;
      this.isAuthenticated = true;
    },
    logout() {
      this.user = null;
      this.isAuthenticated = false;
    },
  },
};
</script>
```

### Vanilla JavaScript

```html
<!DOCTYPE html>
<html>
  <head>
    <script src="https://unpkg.com/stellar-auth"></script>
  </head>
  <body>
    <div id="auth-container"></div>

    <script>
      const auth = new StellarAuth({
        container: "#auth-container",
        network: "mainnet",
        onLogin: (user) => {
          console.log("Logged in:", user);
        },
      });
    </script>
  </body>
</html>
```

## Advanced Configuration

### Custom Styling

```jsx
<StellarAuth
  theme={{
    primaryColor: "#6366f1",
    borderRadius: "8px",
    fontFamily: "Inter, sans-serif",
  }}
  buttonText="Connect Wallet"
  className="my-custom-class"
/>
```

### Custom SEP-10 Server

```jsx
<StellarAuth
  authServer="https://your-sep10-server.com"
  homeDomain="yourdomain.com"
  network="mainnet"
/>
```

### Session Configuration

```jsx
<StellarAuth
  sessionConfig={{
    duration: 3600, // Session duration in seconds
    autoRefresh: true, // Auto-refresh before expiry
    storage: "localStorage", // or 'sessionStorage', 'memory'
  }}
/>
```

## How It Works

Stellar Auth implements the SEP-10 authentication flow:

1. **Challenge Request**: Component requests a challenge from the auth server
2. **User Signs**: User signs the challenge with their Stellar wallet
3. **Token Exchange**: Signed challenge is exchanged for a JWT token
4. **Session Created**: Token is stored securely and session is established
5. **Auto Refresh**: Token is automatically refreshed before expiration

All of this happens behind the scenes. You just get a logged-in user.

## API Reference

### `<StellarAuth>` Component

#### Props

| Prop            | Type                     | Default                | Description                  |
| --------------- | ------------------------ | ---------------------- | ---------------------------- |
| `network`       | `'mainnet' \| 'testnet'` | `'mainnet'`            | Stellar network to use       |
| `authServer`    | `string`                 | Auto-detected          | SEP-10 auth server URL       |
| `homeDomain`    | `string`                 | Auto-detected          | Home domain for auth         |
| `onLogin`       | `(user) => void`         | -                      | Callback when login succeeds |
| `onLogout`      | `() => void`             | -                      | Callback when logout occurs  |
| `onError`       | `(error) => void`        | -                      | Callback when error occurs   |
| `theme`         | `object`                 | Default theme          | Custom styling options       |
| `buttonText`    | `string`                 | `'Login with Stellar'` | Button text                  |
| `sessionConfig` | `object`                 | Default config         | Session management options   |

### `useStellarAuth()` Hook

```jsx
const {
  user, // Current user object
  isAuthenticated, // Boolean auth status
  isLoading, // Loading state
  error, // Error object if any
  login, // Manual login function
  logout, // Logout function
  refreshSession, // Manual session refresh
} = useStellarAuth();
```

### User Object

```typescript
{
  publicKey: string;      // User's Stellar public key
  token: string;          // JWT authentication token
  expiresAt: number;      // Token expiration timestamp
  homeDomain?: string;    // Associated home domain
}
```

## SEP-10 Compliance

Stellar Auth is fully compliant with [SEP-10 (Stellar Web Authentication)](https://github.com/stellar/stellar-protocol/blob/master/ecosystem/sep-0010.md):

- ✅ Challenge-response authentication
- ✅ Transaction signing verification
- ✅ JWT token issuance
- ✅ Token refresh mechanism
- ✅ Multi-signature support
- ✅ Home domain verification

## Security

- Tokens stored securely using best practices
- Automatic token expiration and refresh
- HTTPS-only in production
- No private keys ever stored or transmitted
- XSS and CSRF protection built-in

## Framework Support

- ✅ React
- ✅ Vue
- ✅ Svelte
- ✅ Angular
- ✅ Vanilla JavaScript
- ✅ Next.js
- ✅ Nuxt

## Examples

Check out complete examples in the `/examples` directory:

- Basic React app
- Next.js with SSR
- Vue 3 composition API
- E-commerce dApp
- Social media dApp

## Development

```bash
# Clone the repository
git clone https://github.com/yourusername/stellar-auth.git
cd stellar-auth

# Install dependencies
npm install

# Run development server
npm run dev

# Run tests
npm test

# Build for production
npm run build
```

## Contributing

We welcome contributions! This project aims to make Stellar authentication as simple as possible.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

See [CONTRIBUTING.md](CONTRIBUTING.md) for detailed guidelines.

## Roadmap

- [ ] Social recovery options
- [ ] Multi-wallet support (Freighter, Albedo, Rabet)
- [ ] Biometric authentication
- [ ] Email/SMS fallback
- [ ] Account abstraction support
- [ ] Mobile SDK (React Native)

## License

MIT License - see [LICENSE](LICENSE) for details

## Community & Support

- [Discord](https://discord.gg/stellar-auth)
- [Twitter](https://twitter.com/stellarauth)
- [Documentation](https://docs.stellarauth.dev)
- [Report Issues](https://github.com/yourusername/stellar-auth/issues)

## Why This Matters

Every dApp that implements authentication from scratch:

- Spends 2-3 weeks on auth alone
- Creates inconsistent UX across the ecosystem
- Introduces potential security vulnerabilities
- Loses users to complex onboarding

Stellar Auth fixes this. One component, one standard, one great experience.

---

🔐 Authentication shouldn't be hard. Now it isn't.
