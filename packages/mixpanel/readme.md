# Mixpanel-node

##### _November 23, 2026_ - [v0.25.0](https://github.com/mixpanel/mixpanel-node/releases/tag/v0.25.0)

![Build Status](https://github.com/mixpanel/mixpanel-node/actions/workflows/tests.yml/badge.svg)

This library provides many of the features in the official JavaScript mixpanel library. It is easy to use, and fully async. It is intended to be used on the server (it is not a client module). The in-browser client library is available
at [https://github.com/mixpanel/mixpanel-js](https://github.com/mixpanel/mixpanel-js).

## Repository structure

This repository is an npm workspace with two packages under `packages/`:

- [`packages/mixpanel`](./) — the `mixpanel` SDK published to npm (this readme).
- [`packages/openfeature-server-provider`](../openfeature-server-provider) — the `@mixpanel/openfeature-server-provider` package, an [OpenFeature](https://openfeature.dev) server-side provider backed by Mixpanel feature flags.

## Installation

    npm install mixpanel

## Quick Start

```javascript
// grab the Mixpanel factory
var Mixpanel = require("mixpanel");

// create an instance of the mixpanel client
var mixpanel = Mixpanel.init("<YOUR_TOKEN>");

// for server-side integrations requiring authentication (e.g., importing old events),
// use service account credentials for enhanced security
const { ServiceAccountCredentials } = Mixpanel;
const credentials = new ServiceAccountCredentials(
  "YOUR_SERVICE_ACCOUNT_USERNAME",
  "YOUR_SERVICE_ACCOUNT_SECRET",
  "YOUR_PROJECT_ID",
);
var mixpanel = Mixpanel.init("<YOUR_TOKEN>", { credentials });

// initialize mixpanel client configured to communicate over http instead of https
var mixpanel = Mixpanel.init("<YOUR_TOKEN>", {
  protocol: "http",
});

// turn off keepAlive (reestablish connection on each request)
var mixpanel = Mixpanel.init("<YOUR_TOKEN>", {
  keepAlive: false,
});

// pass the custom logger (default is console)
var mixpanel = Mixpanel.init("<YOUR_TOKEN>", {
  debug: true,
  logger: pinoLogger, // or bunyan, or any other logger that implements the same interface
});

// track an event with optional properties
mixpanel.track("my event", {
  distinct_id: "some unique client id",
  as: "many",
  properties: "as",
  you: "want",
});
mixpanel.track("played_game");

// set an IP address to get automatic geolocation info
mixpanel.track("my event", { ip: "127.0.0.1" });

// track an event with a specific timestamp (up to 5 days old;
// use mixpanel.import() for older events)
mixpanel.track("timed event", { time: new Date() });

// create or update a user in Mixpanel Engage
mixpanel.people.set("billybob", {
  $first_name: "Billy",
  $last_name: "Bob",
  $created: new Date("jan 1 2013").toISOString(),
  plan: "premium",
  games_played: 1,
  points: 0,
});

// create or update a user in Mixpanel Engage without altering $last_seen
// - pass option $ignore_time: true to prevent the $last_seen property from being updated
mixpanel.people.set(
  "billybob",
  {
    plan: "premium",
    games_played: 1,
  },
  {
    $ignore_time: true,
  },
);

// set a user profile's IP address to get automatic geolocation info
mixpanel.people.set(
  "billybob",
  {
    plan: "premium",
    games_played: 1,
  },
  {
    $ip: "127.0.0.1",
  },
);

// set a user profile's latitude and longitude to get automatic geolocation info
mixpanel.people.set(
  "billybob",
  {
    plan: "premium",
    games_played: 1,
  },
  {
    $latitude: 40.7127753,
    $longitude: -74.0059728,
  },
);

// set a single property on a user
mixpanel.people.set("billybob", "plan", "free");

// set a single property on a user, don't override
mixpanel.people.set_once(
  "billybob",
  "first_game_play",
  new Date("jan 1 2013").toISOString(),
);

// increment a numeric property
mixpanel.people.increment("billybob", "games_played");

// increment a numeric property by a different amount
mixpanel.people.increment("billybob", "points", 15);

// increment multiple properties
mixpanel.people.increment("billybob", { points: 10, games_played: 1 });

// append value to a list
mixpanel.people.append("billybob", "awards", "Great Player");

// append multiple values to a list
mixpanel.people.append("billybob", {
  awards: "Great Player",
  levels_finished: "Level 4",
});

// merge value to a list (ignoring duplicates)
mixpanel.people.union("billybob", { browsers: "ie" });

// merge multiple values to a list (ignoring duplicates)
mixpanel.people.union("billybob", { browsers: ["ie", "chrome"] });

// record a transaction for revenue analytics
mixpanel.people.track_charge("billybob", 39.99);

// clear a users transaction history
mixpanel.people.clear_charges("billybob");

// delete a user
mixpanel.people.delete_user("billybob");

// delete a user in Mixpanel Engage without altering $last_seen or resolving aliases
// - pass option $ignore_time: true to prevent the $last_seen property from being updated
// (useful if you subsequently re-import data for the same distinct ID)
mixpanel.people.delete_user("billybob", {
  $ignore_time: true,
  $ignore_alias: true,
});

// Create an alias for an existing distinct id
mixpanel.alias("distinct_id", "your_alias");

// all functions that send data to mixpanel take an optional
// callback as the last argument
mixpanel.track("test", function (err) {
  if (err) throw err;
});

// track multiple events at once
mixpanel.track_batch([
  {
    event: "recent event",
    properties: {
      time: new Date(),
      distinct_id: "billybob",
      gender: "male",
    },
  },
  {
    event: "another recent event",
    properties: {
      distinct_id: "billybob",
      color: "red",
    },
  },
]);

// ============================================================================
// Service Account Authentication (RECOMMENDED - Preferred Method)
// ============================================================================
// Service accounts provide enhanced security for server-to-server integrations.
// This is the PREFERRED authentication method. API secrets are deprecated.
// Learn more: https://developer.mixpanel.com/reference/service-accounts-api
const credentials = new ServiceAccountCredentials(
  "YOUR_SERVICE_ACCOUNT_USERNAME",
  "YOUR_SERVICE_ACCOUNT_SECRET",
  "YOUR_PROJECT_ID",
);

const mixpanel_with_sa = Mixpanel.init("YOUR_TOKEN", { credentials });

// Import old events (uses service account auth)
mixpanel_with_sa.import("old event", new Date(2012, 4, 20, 12, 34, 56), {
  distinct_id: "billybob",
  gender: "male",
});

// Regular tracking (uses token in payload, no auth header needed)
mixpanel_with_sa.track("test event", {
  distinct_id: "billybob",
  plan: "premium",
});

// Service accounts can also be used with feature flags
const mixpanel_flags = Mixpanel.init("YOUR_TOKEN", {
  credentials,
  local_flags_config: {
    // ... config
  },
});

// ============================================================================
// DEPRECATED: API Secret Authentication (Legacy - Not Recommended)
// ============================================================================
// ⚠️  WARNING: API secrets are DEPRECATED and will be removed in a future version.
// Please migrate to Service Account credentials above for enhanced security.
var mixpanel_importer = Mixpanel.init("valid mixpanel token", {
  secret: "valid api secret for project", // DEPRECATED - use ServiceAccountCredentials instead
});

// needs to be in the system once for it to show up in the interface
mixpanel_importer.track("old event", { gender: "" });

mixpanel_importer.import("old event", new Date(2012, 4, 20, 12, 34, 56), {
  distinct_id: "billybob",
  gender: "male",
});

// import multiple events at once
mixpanel_importer.import_batch([
  {
    event: "old event",
    properties: {
      time: new Date(2012, 4, 20, 12, 34, 56),
      distinct_id: "billybob",
      gender: "male",
    },
  },
  {
    event: "another old event",
    properties: {
      time: new Date(2012, 4, 21, 11, 33, 55),
      distinct_id: "billybob",
      color: "red",
    },
  },
]);
```

## Hierarchical Groups

On a project that uses hierarchical groups, Mixpanel builds the distinct id
from `$user_id` and `$company_id`. Create the client with
`hierarchical_groups: true` and identify users with a `MixpanelIdentity`:

```javascript
const Mixpanel = require("mixpanel");
const { MixpanelIdentity } = Mixpanel;

const mixpanel = Mixpanel.init("<YOUR_TOKEN>", { hierarchical_groups: true });
const user = new MixpanelIdentity({ user_id: "user_123", company_id: "acme" });

// events take the identity as the first argument
mixpanel.track(user, "Signup", { plan: "enterprise" });
mixpanel.import(user, "Signup", new Date(2024, 0, 1));

// user profiles: set, set_once, unset, union, remove and delete_user
mixpanel.people.set(user, { role: "admin" });
// or a distinct id Mixpanel built from the company and user
mixpanel.people.set("$company:acme|$user:user_123", { role: "admin" });

// group profiles need a company: pass $company_id in the modifiers
mixpanel.groups.set(
  "$company_id",
  "acme",
  { tier: "enterprise" },
  { $company_id: "acme" },
);
mixpanel.groups.set(
  "department",
  "finance",
  { budget: 100000 },
  { $company_id: "acme" },
);
```

A `MixpanelIdentity` takes any of `distinct_id`, `user_id`, `company_id` and
`device_id`. An identity with only a `device_id` tracks anonymous events.

User profiles on these projects are group profiles keyed by `$user_id` within
the company, so every user profile update goes to `/groups` and nothing is
sent to `/engage`. A user profile update takes a `MixpanelIdentity` with a
`user_id` and `company_id`, or a distinct id of the form
`$company:{company}|$user:{user}`; any other distinct id throws
`MixpanelArgumentError`. Events are unaffected: `track` and `import` send a
distinct id as given. `people.increment`, `people.append`,
`people.track_charge`, `people.clear_charges` and `alias` throw
`MixpanelUnsupportedOperationError`. A user id sent without a company (and
without a device id) names a separate user that cannot be merged afterwards,
so it throws `MixpanelArgumentError`, as does a hierarchical identity on a
client created without `hierarchical_groups`. A group profile update without a
company throws `MixpanelCompanyRequiredError`. These errors are thrown when
the method is called, before anything is sent.

## Service Account Authentication

**Documentation:** https://developer.mixpanel.com/reference/service-accounts-api

### When to Use Service Accounts

Service account credentials are **required** for:

- **Importing historical events** - Events older than 5 days via `/import` endpoint
- **Server-side feature flags** - Evaluating feature flags with authentication

Service accounts are **NOT needed** for:

- **Regular event tracking** - `track()` uses project token only
- **People analytics** - `people.set()`, `people.increment()`, etc.
- **Group analytics** - `groups.set()`, etc.

### Migrating from API Secrets (Deprecated)

If you're currently using API secrets (deprecated), here's how to upgrade:

**Before (deprecated):**

```javascript
// Old method - still works but deprecated
var mixpanel = Mixpanel.init("TOKEN", {
  secret: "your-api-secret",
});

mixpanel.import("event", new Date(2020, 1, 1), {
  distinct_id: "user123",
});
```

**After (recommended):**

```javascript
// New method - enhanced security with service accounts
const { ServiceAccountCredentials } = Mixpanel;

const credentials = new ServiceAccountCredentials(
  "service-account-username", // From Mixpanel project settings
  "service-account-secret", // From Mixpanel project settings
  "project-id", // Your Mixpanel project ID
);

var mixpanel = Mixpanel.init("TOKEN", { credentials });

mixpanel.import("event", new Date(2020, 1, 1), {
  distinct_id: "user123",
});
```

**Key differences:**

- Service accounts use username/secret pairs instead of a single shared secret
- Project ID is explicitly specified for better security
- Each service account can have specific permissions
- Easier to rotate credentials without affecting other integrations
- **Learn more:** https://developer.mixpanel.com/reference/service-accounts-api

## FAQ

**Where is `mixpanel.identify()`?**

`mixpanel-node` is a server-side library, optimized for stateless shared usage; e.g.,
in a web application, the same mixpanel instance is used across requests for all users.
Rather than setting a `distinct_id` through `identify()` calls like Mixpanel client-side
libraries (where a single Mixpanel instance is tied to a single user), this library
requires you to pass the `distinct_id` with every tracking call. See
https://github.com/mixpanel/mixpanel-node/issues/13.

**How do I get or set superproperties?**

See the previous answer: the library does not maintain user state internally and so has
no concept of superproperties for individual users. If you wish to preserve properties
for users between requests, you will need to load these properties from a source specific
to your app (e.g., your session store or database) and pass them explicitly with each
tracking call.

## Tests

    # in the mixpanel directory
    npm install
    npm test

## Alternative Clients and Related Tools

- [Mixpanel-CLI](https://github.com/FGRibreau/mixpanel-cli) - CLI for Mixpanel API (currently only supports tracking functions)
- [Mixpanel Data Export](https://github.com/michaelcarter/mixpanel-data-export-js) - Supports various query and data-management APIs; runs in both Node.js and browser
- [Mixpanel Data Export (strawbrary)](https://github.com/strawbrary/mixpanel-data-export-js) - Fork of previous library, optimized for Node.js with support for streaming large raw exports

## Attribution/Credits

Heavily inspired by the original js library copyright Mixpanel, Inc.
(http://mixpanel.com/)

Copyright (c) 2014-21 Mixpanel
Original Library Copyright (c) 2012-14 Carl Sverre

Contributions from:

- [Andres Gottlieb](https://github.com/andresgottlieb)
- [Ken Perkins](https://github.com/kenperkins)
- [Nathan Rajlich](https://github.com/TooTallNate)
- [Thomas Watson Steen](https://github.com/watson)
- [Gabor Ratky](https://github.com/rgabo)
- [wwlinx](https://github.com/wwlinx)
- [PierrickP](https://github.com/PierrickP)
- [lukapril](https://github.com/lukapril)
- [sandinmyjoints](https://github.com/sandinmyjoints)
- [Jyrki Laurila](https://github.com/jylauril)
- [Zeevl](https://github.com/zeevl)
- [Tobias Baunbæk](https://github.com/freeall)
- [Eduardo Sorribas](https://github.com/sorribas)
- [Nick Chang](https://github.com/maeldur)
- [Michael G](https://github.com/gmichael225)
- [Tejas Manohar](https://github.com/tejasmanohar)
- [Eelke Boezeman](https://github.com/godspeedelbow)
- [Jim Thomas](https://github.com/Left47)
- [Frank Chiang](https://github.com/chiangf)
- [Morgan Croney](https://github.com/cruzanmo)
- [Cole Furfaro-Strode](https://github.com/colestrode)
- [Jonas Hermsmeier](https://github.com/jhermsmeier)
- [Marko Klopets](https://github.com/mklopets)
- [Cameron Diver](https://github.com/CameronDiver)
- [veerabio](https://github.com/veerabio)
- [Will Neild](https://github.com/wneild)
- [Elijah Insua](https://github.com/tmpvar)
- [Arsal Imam](https://github.com/ArsalImam)
- [Aleksei Iatsiuk](https://github.com/iatsiuk)
- [Vincent Giersch](https://github.com/gierschv)

## License

Released under the MIT license. See file called LICENSE for more
details.
