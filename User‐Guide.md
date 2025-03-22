### **Important Pre-Checks**

1. **Invite the Bot** to your server with the necessary permissions (including slash commands).
2. An **administrator** must run `/verify <password>` to unlock the rest of the bot’s functionality.
3. Some commands require a **role** named `clippers` (case-insensitive) or administrative rights.
4. **Admin-only** commands are restricted to Discord administrators only.

### **Command List & Usage**

**1) `/verify <password>` (Admin Only)**

- Purpose: Verifies your server with a given password.
- Effect: Once verified, all bot commands become available.
- Usage Example: `/verify Password`

**2) `/register <username>` (Requires Clippers Role or Admin)**

- Purpose: Links your TikTok account to your Discord user by verifying you own it.
- Process:
1. You receive a random string to place in your TikTok profile description.
2. The bot checks if your profile has that string for up to 10 minutes.
3. If found, your TikTok account is registered.
- Usage Example: `/register OfficialTikTokUsername`

**3) `/submit <tiktok_link>` (Requires Clippers Role or Admin)**

- Purpose: Submits a TikTok video you own so that the bot can track its stats.
- Conditions: You must have registered the TikTok account that owns the video first.
- Usage Example: `/submit https://www.tiktok.com/@OfficialTikTokUsername/video/123456789`

**4) `/checkviews <tiktok_link>` (Requires Clippers Role or Admin)**

- Purpose: Shows how many views the tracked video has, versus when it was first submitted.
- Conditions: The video must already be tracked (via /submit).
- Usage Example: `/checkviews https://www.tiktok.com/@OfficialTikTokUsername/video/123456789`

**5) `/stats [user (optional)]` (Requires Clippers Role or Admin)**

- Purpose: Displays a summary of tracked video stats for a specific user, or for yourself if you don’t specify one.
- Usage Examples:
- For yourself: `/stats`
- For another user: `/stats @SomeUser`

**6) `/list [page (optional)] `(Admin Only)**

- Purpose: Lists all TikTok videos that the bot is currently tracking, 10 at a time.
- Usage Examples:
- First page: `/list`
- Second page: `/list 2`

**7) `/removeaccount <username> `(Admin Only)**

Purpose: Removes a registered TikTok account from the database.
Usage Example: `/removeaccount OfficialTikTokUsername`

**8) `/removetiktok <tiktok_link>` (Admin Only)**

- Purpose: Removes a single tracked TikTok video from the database, stopping its stat tracking.
- Usage Example: `/removetiktok https://www.tiktok.com/@OfficialTikTokUsername/video/123456789`

**9) `/leaderboard` (Admin Only)**

- Purpose: Displays the top 10 tracked TikTok videos, sorted by their last-known view count.
- Usage Example: `/leaderboard`

**10) `/registerskip <member> <username>` (Admin Only)**

- Purpose: Instantly registers a TikTok account to a specific Discord user, skipping the standard verification process.
- Usage Example: `/registerskip @SomeUser OfficialTikTokUsername`

11) /listaccounts [page (optional)] (Admin Only)

- Purpose: Lists all registered TikTok accounts in the bot’s system, 10 at a time.
- Usage Examples:
- First page: `/listaccounts`
- Second page: `/listaccounts 2`

### Additional Notes

- Verify First: The bot must be verified in your server (/verify <password>) before you can use most commands.
- Roles & Permissions:
- Commands marked “(Requires Clippers Role or Admin)” can only be used by administrators or members with a role named clippers.
- Commands marked “(Admin Only)” strictly require Discord administrative privileges.
- Automatic Updates: The bot periodically updates video stats every few minutes, so view counts and other metrics will refresh automatically.
- Ephemeral Responses: Some commands reply with ephemeral messages, which are only visible to the user who triggered the command.
- Use these slash commands according to your Discord permissions, and the bot will handle TikTok account registrations and video stats tracking in your server!