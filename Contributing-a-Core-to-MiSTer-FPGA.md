MiSTer is an open project and welcomes developers who want to contribute new cores. To have your core integrated into the platform, follow these ten steps:

1. Make sure the project provides preservation value by implementing the original system accurately. Fully AI generated code should meet a minimum reasonable bar for readability and include some evidence of quality and accuracy testing.

2. Publish the project as a public GitHub repository under a compatible open-source license, such as GPLv3 or MIT.

3. Follow the standard repository structure described in the [MiSTer core template](https://github.com/MiSTer-devel/Template_MiSTer):

   * `sys/` — MiSTer framework files
   * `rtl/` — Core implementation files
   * `releases/` — Binary releases and MRA files

   Include the standard `.qpf`, `.qsf`, `.srf`, `.sdc`, `.sv`, `files.qip`, `clean.bat` and `.gitignore` files required by the template. See its `README.md` for details.

4. Make sure the contents of `sys/` are compatible with the framework in the template repository.

5. Follow the [MiSTer development principles and coding guidelines](https://mister-devel.github.io/MkDocs_MiSTer/developer/principles), and consult the additional core-development resources listed under **Development** in the wiki sidebar.

6. Add at least one fully functional compiled release to the `releases/` folder using this format:

   ```xml
   <core_name>_YYYYMMDD.rbf
   ```

   For arcade cores, use:

   ```xml
   Arcade-<core_name>_YYYYMMDD.rbf
   ```

7. Arcade cores must also include MRA files in the `releases/` folder, and all included games must be fully playable.

   Each MRA must comply with the [MRA specification](https://github.com/MiSTer-devel/Wiki_MiSTer/wiki/Arcade-Roms-and-MRA-files) and include:

   ```xml
   <rbf>{core_name}</rbf>
   ```

   Place only one primary MRA per game directly under `releases/`.

   Alternative MRAs may be placed under:

   ```xml
   releases/_alternatives/_<game_name>/<version_name>.mra
   ```

   The MRA paths must not conflict with any existing MRA files on the platform.

8. Send an email to [newcores.misterfpga@gmail.com](mailto:newcores.misterfpga@gmail.com) with a link to the GitHub repository and request an invitation to the `MiSTer-devel` GitHub organization. Emails without a valid GitHub repository link may be automatically filtered out. Your request will be reviewed within a few days.

9. After receiving the invitation, transfer the repository to `MiSTer-devel`.

   You will remain the primary maintainer, retaining full control. Hosting the repository in the organization allows other developers to help maintain it if you become unavailable for an extended period.

10. After the transfer is complete, add the core to the appropriate section of the [List of Cores](https://github.com/MiSTer-devel/Wiki_MiSTer/wiki/Cores).

    For non-arcade cores, also specify a valid and unique **Home folder**. This folder is used by MiSTer to load files associated with the core, so make sure it does not conflict with an existing core.

Once these steps are complete, the core will be integrated into MiSTer and distributed automatically through the updater.

Thank you for contributing and for helping keep MiSTer development collaborative, constructive, and respectful.