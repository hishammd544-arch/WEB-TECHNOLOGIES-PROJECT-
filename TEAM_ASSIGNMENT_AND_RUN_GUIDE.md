# Hotel Management System — Team Work Allocation

This is the complete source project copied from the supplied ZIP. The original `.git` history and unrelated personal DOCX were excluded. Existing project files are kept in their original locations so the existing relative links are not broken by rearranging folders.

## Team responsibilities

| Member | Module | Branch |
|---|---|---|
| Person1 | Admin | `person1-admin` |
| Person2 | Receptionist | `person2-receptionist` |
| Person3 | Room Service | `person3-roomservice` |
| Person4 | Customer | `person4-customer` |

Each member's exact file list is in `TEAM_HANDOFF/Person.../HANDOFF.md`. Shared login/authentication files are listed in each handoff; coordinate changes with the team leader.

## Shared files

`login.html`, `Signin.html`, `Forgetpass.html`, `js/login.js`, `js/Singin.js`, `js/common.js`, `js/data.js`, and shared image assets. Team leader should own integration of these files.

## GitHub workflow

1. Team leader creates one GitHub repository and uploads this project to `main`.
2. Each member clones the same repository.
3. Each member creates their named branch and edits only their assigned files.
4. Each member commits and pushes their branch, then opens a Pull Request into `main`.
5. Team leader reviews conflicts and tests the merged project. Never replace the whole repository with a member's separate ZIP.

## Run in VS Code

1. Extract the ZIP.
2. Open the `Hotel_Management_System_Team_Package` folder in VS Code.
3. Install the **Live Server** extension.
4. Right-click `login.html` and choose **Open with Live Server**.
5. Use the demo login values documented in `js/login.js` (do not use real passwords).

## Important source limitations to fix during integration

- The uploaded project is HTML/CSS/JavaScript with browser storage; it does not include `.cs`, `.csproj`, `.sln`, ASP.NET Core, or a database implementation.
- Some original paths appear inconsistent (for example `Customer_JS` vs `customer_JS`, `Js(Samia)` vs `JS(Samia)`, and paths containing the old parent-folder name).
- Customer pages link to `logout.html`, but that page was not present in the supplied file list.
- Because of these existing issues, the source is provided as the complete team starting point, not represented as fully tested or fully runnable. Fix paths and test each role before final submission.
