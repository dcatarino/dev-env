---
name: test-odoo-ui
description: This skill should be used when testing an Odoo user-interface feature end to end, in a local 360-work environment. It prepares or reuses a dedicated test database, installs or upgrades the affected modules, ensures Odoo is running, signs in as admin/admin, and hands the ready database URL to browser automation.
version: 1.4.0
---

# Test Odoo UI end to end

Prepare the Odoo database and authenticated web entry point before exercising
the requested feature with browser automation. Identify the addon modules
affected by the change from the checked-out code, and use a dedicated reusable
database: `odoo_ui_e2e` by default, or a feature-specific name when isolated
state is useful. Never use the unit-test database.

## Local 360-work environment

From inside the repository folder:

1. Create the database on first use, or upgrade the modules on later runs:

   ```bash
   360-work odoo bin -- -d odoo_ui_e2e -i module_a,module_b --stop-after-init   # first run
   360-work odoo bin -- -d odoo_ui_e2e -u module_a,module_b --stop-after-init   # later runs
   ```

   On Odoo 19 and later, add `--with-demo` to the first run when demo records
   help the scenario; older versions load demo data by default. A new database
   signs in with `admin` / `admin`.
2. Start the server with `360-work odoo up`; it prints the URL
   (`http://localhost:<port>`). After a Python change, restart it with
   `360-work odoo down` and `360-work odoo up`.
3. Open `<URL>/web/login?db=odoo_ui_e2e` with the available browser
   automation (for example Claude in Chrome) and sign in.

When a click by coordinates does not register, click the element by
reference or from JavaScript (`element.click()`), and check the network
requests before concluding that the UI is broken.

## Exercise the UI

1. Navigate through the actual user workflow requested by the user. Assert the
   visible behavior and capture concise evidence for failures.
2. Report the database, the URL, the tested flow, and the result. Keep the
   database unless the user explicitly asks for cleanup.
