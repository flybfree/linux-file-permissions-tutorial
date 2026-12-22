# Linux File Permissions — Interactive Tutorial

A self-contained, browser-based tutorial for learning Linux file permissions. No build step or external dependencies are required.

## Use it

Open [`index.html`](index.html) in a browser, or serve this directory with any static web server.

## What you'll learn

- Read the owner, group, and other permission classes in `ls -l` output.
- Toggle read, write, execute, and sticky bits and see symbolic and octal modes update.
- Simulate access checks for files and directories, including traversal and sticky-directory deletion rules.
- Compare numeric and symbolic `chmod` forms and calculate new file/directory modes with an interactive `umask` calculator.
- Check your understanding with a short quiz.

The access simulator is an educational model. Actual Linux access may also depend on parent-directory permissions, ACLs, capabilities, mount options, and security modules such as SELinux or AppArmor.

## GitHub Pages

To publish it, enable GitHub Pages for the `main` branch and the root (`/`) directory in the repository's **Settings → Pages**. The tutorial is already at `index.html`.

## License

The [MITNC-1.0 (MIT + NO CLAUDE)](LICENSE) license (`LicenseRef-MITNC-1.0`) applies only to original copyrightable material that flybfree owns or has authority to license. Third-party material, public-domain material, existing third-party license terms, attribution notices, and previously granted rights remain unaffected.
