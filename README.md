# MeetPro Product and Engineering Roadmap

**Purpose:** turn the current MeetPro prototype into a reliable, secure, small-room meeting product, one verified step at a time.

**Current assessment:** MeetPro has a good MVP foundation, but it is not production-ready. The first priority is to make the complete meeting flow reliable before adding more features.

**Recommended execution rule:** complete the phases in order. Do not begin a later phase while an earlier phase has a failing acceptance criterion.

## Current baseline

- Frontend production build: passing.
- Backend JavaScript syntax checks: passing.
- Frontend lint: failing with 6 errors.
- Backend automated tests: not present.
- Main product flow: not yet verified with two or more real browsers.
- Current practical meeting target: 2–4 participants until TURN/SFU work is complete.
- Product position: promising focused MVP, not yet ready to compete as a general Zoom/Meet replacement.

## Phase 0 — Establish a safe baseline

### 0.1 Create a clean working checkpoint

- [ ] Commit or otherwise save the current working state.
- [ ] Do not commit either `.env` file.
- [ ] Record the current Node.js and npm versions.
- [ ] Confirm that both frontend and backend install from their lockfiles.

**Done when:** the project can be restored to this exact starting point and secrets are not tracked.

### 0.2 Add a simple issue log

- [ ] Track each defect with: ID, severity, reproduction steps, expected behavior, actual behavior, fix, and verification.
- [ ] Use this roadmap as the parent checklist and the issue log for detailed bugs.

**Done when:** every reported bug has a place to record evidence and verification.

## Phase 1 — Make local development work reliably

### 1.1 Standardize the ports and URLs

- [ ] Set `VITE_API_BASE_URL=http://localhost:8080/api` in `meetProFrontend/.env`.
- [ ] Set `VITE_SOCKET_URL=http://localhost:8080` in `meetProFrontend/.env`.
- [ ] Replace the hardcoded Socket.IO URL in `meetProFrontend/src/socket/socket.js`.
- [ ] Replace hardcoded `8000` meeting links in the backend.
- [ ] Update the Swagger server URL to use the backend port.
- [ ] Configure separate development and production values.

**Done when:** the frontend can register, log in, call an authenticated API, and connect to Socket.IO without any hardcoded `8000` URL.

### 1.2 Make startup fail clearly

- [ ] Validate required backend environment variables at startup.
- [ ] Await MongoDB connection before starting the HTTP server.
- [ ] Add a `/health` endpoint that reports API and database status.
- [ ] Add graceful shutdown for HTTP server, Socket.IO, and MongoDB.

**Done when:** a missing configuration or unavailable database produces a clear startup error and the server does not claim to be ready prematurely.

### 1.3 Add centralized API error handling

- [ ] Add an Express error middleware.
- [ ] Return consistent JSON errors: `success`, `message`, `code`.
- [ ] Avoid returning stack traces or database details in production.
- [ ] Wrap all async controllers consistently.

**Done when:** invalid requests and server errors return predictable JSON instead of inconsistent HTML or raw errors.

## Phase 2 — Repair the core meeting lifecycle

### 2.1 Fix scheduled meeting start

- [ ] Change `req.user.Id` to `req.user._id` in the start controller.
- [ ] Add a test for host start.
- [ ] Add a test proving a non-host cannot start the meeting.

**Done when:** a scheduled host can start exactly once and the meeting becomes `ACTIVE`.

### 2.2 Make meeting status authoritative

- [ ] Set `status: "ENDED"` whenever a meeting ends.
- [ ] Make `getActiveMeeting()` require both `status === "ACTIVE"` and `isActive === true`.
- [ ] Reject join, chat, mute, kick, and approval operations after ending.
- [ ] Decide and document whether a host leaving always ends the meeting.

**Done when:** no user can interact with an ended meeting through either HTTP or Socket.IO.

### 2.3 Complete waiting-room behavior

- [ ] Implement backend `reject-join`.
- [ ] Remove the rejected user from `waitingRoom`.
- [ ] Emit `join-rejected` to the rejected user.
- [ ] Remove waiting-room entries when a user cancels or disconnects.
- [ ] Prevent duplicate approval requests under concurrent requests.

**Done when:** request, approve, reject, cancel, and reconnect all produce the correct state and UI message.

### 2.4 Fix client meeting state and reconnection

- [ ] Set the client socket's `meetingId` whenever it joins.
- [ ] Rejoin only after Socket.IO reconnects and the user is still authorized.
- [ ] Clear participants, messages, and peer connections when leaving.
- [ ] Clean up all timers and listeners when the meeting page unmounts.
- [ ] Handle `join-denied`, `join-error`, and `meeting-error` in the UI.

**Done when:** refreshing or briefly disconnecting does not create duplicate participants, stale chat, or a permanently blank meeting page.

## Phase 3 — Repair media and chat behavior

### 3.1 Separate camera and microphone state

- [ ] Use separate camera and microphone tracks.
- [ ] Turning off the camera must not stop audio.
- [ ] Turning off the microphone must update the local track and remote state.
- [ ] Handle permission denied, device missing, and device changes.

**Done when:** camera and microphone can be toggled independently in two browsers.

### 3.2 Make mute state authoritative

- [ ] Emit `mute-self` and `unmute-self` from the frontend.
- [ ] Update participant state for every attendee.
- [ ] Add real host mute buttons or remove unused `onMute`/`onUnmute` props.
- [ ] Return socket errors to the requesting client.

**Done when:** a participant's mute indicator is correct for all users and host mute works visibly.

### 3.3 Harden chat

- [ ] Validate message payloads on the server.
- [ ] Add a maximum message length.
- [ ] Add per-user message rate limiting.
- [ ] Reject chat messages from users not currently in the meeting.
- [ ] Add a compound MongoDB index on meeting and creation time.
- [ ] Reset chat state when changing meetings.

**Done when:** chat cannot be spammed, oversized messages are rejected, and messages never leak between meetings.

### 3.4 Improve WebRTC reliability

- [ ] Queue ICE candidates until the matching peer connection exists.
- [ ] Handle peer connection failures and restart ICE when appropriate.
- [ ] Add a configurable TURN server.
- [ ] Test same LAN, different home networks, mobile hotspot, and restrictive networks.

**Done when:** two to four users can consistently publish and receive audio/video across different networks.

## Phase 4 — Secure authentication and authorization

### 4.1 Enforce account verification

- [ ] Prevent unverified users from logging in.
- [ ] Return a clear `EMAIL_NOT_VERIFIED` response.
- [ ] Allow the user to resend OTP from the login flow.
- [ ] Normalize email addresses before querying and saving.

**Done when:** an unverified account cannot obtain an access token.

### 4.2 Make OTP secure and consistent

- [ ] Generate OTPs with a cryptographically secure API.
- [ ] Hash OTPs before storing them, or store them with a short-lived one-way digest.
- [ ] Align backend expiry, email copy, and frontend countdown.
- [ ] Enforce maximum verification attempts server-side.
- [ ] Rate-limit registration, resend, and verification.
- [ ] Invalidate old OTPs after a successful verification or resend.

**Done when:** OTP abuse, brute force, and resend spam are controlled by the backend rather than only by frontend state.

### 4.3 Harden tokens and cookies

- [ ] Store refresh-token hashes instead of raw refresh tokens.
- [ ] Use `httpOnly`, `secure`, and an intentional `sameSite` policy in production.
- [ ] Rotate refresh tokens and detect reuse.
- [ ] Validate token secrets and expiry configuration at startup.
- [ ] Decide whether to keep access tokens in memory instead of `localStorage`.

**Done when:** token theft and replay risk are documented and reduced, and production cookies work only over HTTPS.

### 4.4 Add authorization checks everywhere

- [ ] Return immediately when `protect` cannot find the user.
- [ ] Validate meeting ownership and participant membership for every action.
- [ ] Prevent hosts from muting or kicking themselves unless explicitly intended.
- [ ] Protect the `/meeting/:id` frontend route.
- [ ] Remove the fake guest token or implement a real guest-session design.

**Done when:** every meeting operation has a server-side authorization test.

## Phase 5 — Correct data, history, and audit behavior

### 5.1 Repair meeting logs

- [ ] Add every emitted action to the `MeetingLog` enum, or centralize action constants.
- [ ] Stop silently swallowing logging failures without observability.
- [ ] Add `meetingId` and `createdAt` indexes.
- [ ] Add tests for create, schedule, start, approve, join, leave, mute, kick, and end.

**Done when:** every important lifecycle action creates a valid audit record.

### 5.2 Repair history filters

- [ ] Support search, date range, and status consistently in the list endpoint.
- [ ] Filter status using `leftAt` rather than the virtual field directly.
- [ ] Correct one-sided date ranges.
- [ ] Remove the invalid `actor` search field or join the correct meeting/user data.
- [ ] Decide whether history represents meetings or individual join sessions.

**Done when:** every visible filter changes the result correctly and has an API test.

### 5.3 Model rejoin sessions correctly

- [ ] Replace the unique `{ meetingId, user }` history constraint if multiple sessions are required.
- [ ] Create a new session record for each join, or explicitly update one session by product decision.
- [ ] Record `joinedAt`, `leftAt`, and the reason for leaving where useful.

**Done when:** a user who leaves and rejoins appears correctly in history.

### 5.4 Repair exports

- [ ] Correct the Excel content type.
- [ ] Apply exactly the same filters as the list endpoint.
- [ ] Include meeting ID, role, start, end, duration, and status.
- [ ] Add a maximum export size or move large exports to a background job.

**Done when:** an exported file matches the filtered UI result and remains safe for large datasets.

## Phase 6 — Testing and code quality

### 6.1 Add backend tests

- [ ] Add a test runner and test database strategy.
- [ ] Test registration, OTP, login, refresh, logout, and authorization.
- [ ] Test meeting create, schedule, start, request, approve, reject, leave, and end.
- [ ] Test invalid IDs, unauthorized users, duplicate requests, and ended meetings.
- [ ] Test Socket.IO authentication and core meeting events.

**Done when:** backend tests run in CI and cover all release-blocking behavior.

### 6.2 Add frontend tests

- [ ] Test login, register, OTP, route protection, and token expiry behavior.
- [ ] Test meeting state transitions and waiting-room UI.
- [ ] Test camera/microphone control state.
- [ ] Test history filters and export action.

**Done when:** the main user journey has automated browser coverage.

### 6.3 Make lint clean

- [ ] Fix the Vite ESM `__dirname` lint error.
- [ ] Fix Fast Refresh export violations by separating contexts/hooks.
- [ ] Remove or replace debug `console.log` statements.
- [ ] Fix `useUserSearch` effect state update.
- [ ] Add backend linting and formatting.

**Done when:** frontend lint and backend lint pass with zero errors.

### 6.4 Add CI checks

- [ ] Install dependencies from lockfiles.
- [ ] Run frontend lint and build.
- [ ] Run backend syntax/lint/tests.
- [ ] Fail the pipeline for secrets, lint errors, and failed tests.

**Done when:** every pull request receives the same automated quality checks.

## Phase 7 — Performance and scaling

### 7.1 Optimize MongoDB usage

- [ ] Add indexes for meeting history, logs, chats, and common filters.
- [ ] Use atomic updates for mute, join, leave, and waiting-room transitions where possible.
- [ ] Avoid loading or saving the whole meeting document for every small event.
- [ ] Put practical limits on participants, waiting-room entries, and chat history.

**Done when:** load tests show stable latency for the supported room size.

### 7.2 Make Socket.IO horizontally scalable

- [ ] Add a Redis adapter before running multiple backend instances.
- [ ] Configure a load balancer and WebSocket support.
- [ ] Add connection limits and event rate limits.
- [ ] Add metrics for connected users, rooms, events, and failures.

**Done when:** two backend instances can serve the same meeting without broken rooms or events.

### 7.3 Move beyond peer-to-peer mesh

- [ ] Set and document the maximum supported mesh room size.
- [ ] Compare an SFU option: LiveKit, mediasoup, Janus, Agora, or Twilio.
- [ ] Prototype one SFU integration before promising larger meetings.
- [ ] Measure CPU, upload, download, connection time, and failure rate.

**Done when:** the media architecture matches the meeting size promised to customers.

## Phase 8 — Product readiness

### 8.1 Finish the core collaboration product

- [ ] Send real invitation emails for scheduled meetings.
- [ ] Add a proper user search endpoint instead of mock users.
- [ ] Add calendar links or calendar integration.
- [ ] Add meeting reminders and notifications.
- [ ] Add a clear meeting link that opens the frontend meeting route.
- [ ] Add device selection and pre-join camera/microphone preview.

### 8.2 Finish billing only after the free flow works

- [ ] Decide the free and premium limits.
- [ ] Replace dummy payment behavior with a real payment provider integration.
- [ ] Verify payment webhooks server-side.
- [ ] Fix subscription start and end dates.
- [ ] Add billing history and failed-payment handling.

### 8.3 Choose a focused market

- [ ] Pick one primary audience: coaching, interviews, education, consultations, or internal teams.
- [ ] Define the specific problem that the approval flow and audit history solve.
- [ ] Interview potential users before building broad features.
- [ ] Measure activation, completed meetings, repeat usage, and invite conversion.

**Product recommendation:** position MeetPro around a focused workflow instead of trying to be a general-purpose Zoom clone.

## Release gates

Do not call the product production-ready until all of these are true:

- [ ] Frontend and backend use environment-based URLs.
- [ ] The full two-user meeting flow works in two browsers.
- [ ] Scheduled meetings work from creation through start and end.
- [ ] Waiting-room approve and reject both work.
- [ ] Audio, video, camera toggle, microphone toggle, and mute state work correctly.
- [ ] Ended meetings cannot be rejoined or modified.
- [ ] Unverified users cannot log in.
- [ ] OTP and refresh-token flows are rate-limited and secure.
- [ ] History filters and exports are correct.
- [ ] Frontend and backend lint pass.
- [ ] Automated tests pass in CI.
- [ ] HTTPS, WSS, TURN, monitoring, backups, and deployment secrets are configured.

## First five tasks to execute now

1. [ ] Fix frontend environment variables and all `8000`/`8080` mismatches.
2. [ ] Fix scheduled meeting start (`req.user._id`).
3. [ ] Implement `reject-join` and test the complete waiting-room flow.
4. [ ] Fix meeting end state and block all operations on ended meetings.
5. [ ] Fix camera/microphone separation and broadcast mute state.

After these five tasks, run a two-browser manual test before starting the security phase.
