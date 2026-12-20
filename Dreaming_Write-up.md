# Dreaming — TryHackMe Machine Write-up

Difficulty: Easy  
Operating system: Linux  
Room: TryHackMe Dreaming

> Scope: This is a high-level account of an authorized TryHackMe lab. This public version omits target addresses, credentials, flag values, exploit payloads, reverse-shell commands, and screenshots that have not been reviewed for sensitive information.

## Initial enumeration

I began with a port scan and found SSH and HTTP exposed. The website showed a default page, so directory enumeration was useful: it led to a Pluck CMS login page.

After identifying the application and its version, I investigated the login flow and the security issues associated with that release. The authenticated file-upload weakness provided a route to initial access as the web-service account. I then reviewed local files and found credentials that allowed movement to another user.

## Local privilege escalation

The next stage came from checking the user's shell history, database access, and sudo permissions. A permitted Python script read database-backed values and passed them to a shell-executing interface without safe argument handling. That design flaw allowed a database value to be interpreted as an operating-system command in the lab.

After moving to the next account, I inspected scheduled jobs and their dependencies. A backup task imported a Python module that the current user could modify. Because the scheduled task ran with greater privileges, trusting that writable module created a path to the final flag.

## What I learned

- Enumerate web content and identify the application version before choosing a direction.
- Treat credentials stored in application files, shell history, and database configuration as secrets; avoid reusing them across accounts.
- Review sudo rules, scheduled tasks, and the permissions of every script and dependency they load.
- Never build shell commands from untrusted input. Use safe process APIs with argument arrays and validate data at the boundary.
- Keep privileged jobs and their imported code writable only by trusted administrators; use least privilege and integrity monitoring.

## Defensive takeaways

The compromise chain relied on several preventable weaknesses: an outdated CMS with an unsafe upload path, exposed credentials, unsafe shell invocation, permissive sudo configuration, and a scheduled task that trusted a user-writable dependency. Patching the CMS, rotating exposed credentials, removing unnecessary sudo access, avoiding shell interpretation, and locking down scheduled-task dependencies would break the chain at multiple points.

This walkthrough is intentionally an overview rather than a reproduction guide. It does not include the room's credentials, flags, target IP, or exploit commands.
