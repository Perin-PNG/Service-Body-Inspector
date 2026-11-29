# Parts sheet

`parts.csv` is the single source of truth for the Order tab. Edit it in any spreadsheet, keep the column names, and save as CSV. The site reads `catalog/parts.csv` and `catalog/chassis.csv` when it loads; the page also carries a built-in copy so it works offline.

Prices are Reading Truck Body list prices, revised 12/11/2018, F.O.B. Reading, PA. They may be out of date: confirm every price with Reading before ordering.

## parts.csv columns

| Column | What it holds |
|---|---|
| part_id | The maker's part number, unique |
| manufacturer | Body or part maker. "Choose the … maker" marks a part with no maker picked yet |
| category | Groups the Order tab. Bodies use "Service bodies" |
| family | Versions of one option share a family, for example one bumper in several sizes |
| display_name | Name shown in the app and on the build sheet |
| series | SL, CL (Classic II) or both, separated by `;` |
| body_fit | Body sizes it fits, like `98SW;108DW`. `CL:98SW` limits a size to one series. Blank fits all |
| material_fit | steel or aluminum. Blank fits both |
| chassis_make | Ford, GM, RAM, International. Blank fits all |
| ca | Cab-to-axle in inches the item needs. Blank fits all |
| weight_lbs | Added weight. Negative for a saving |
| base_price | List price in USD. Blank when the list doesn't print one. Negative for a credit |
| price_basis | installed, shipped loose, each, credit, included |
| qty_max | Most you can order on one body |
| side | `choose` asks roadside or curbside |
| mount_point | Where it goes, for the build sheet and its layout map |
| choose_one | Items sharing a group replace each other |
| requires | Families it needs. `;` means and, `|` means or |
| excludes | Families it can't go with |
| adds | Part ids that come with it |
| required_when | Conditions that add it by itself: `make=Ford`, `flag=supp`, `size=98SW`, `opt=FAMILY`, with `|` for or, `!` for not and `;` for and |
| model | How the 3D model shows it, like `bumper:hd` or `paint:#f4f4f2` |
| glb_model_path | Optional 3D file for the part |
| source_page | Page in Reading's list |
| notes | Shown with the item and on the build sheet |
