# Support Desk category row declarations

The HD, SD and controller SupportDeskGMCallWidget forms of retail build
`2012.09.19.0001` select the same styled ComboBoxItem template shape.
These are `client_extraction` findings about the form and its resource
dictionaries.

## Input identity

Paths are relative to `client/sqwt`.

| Input | Installed bytes and SHA-256 | Decoded XML bytes and SHA-256 |
| --- | --- | --- |
| `widget/SupportDeskGMCallWidget.form` | 7166, `c4469c6663f6d5b24f25a496cb4be2c0be47c20502b3bd1e5cb97c42d3ea5f36` | 7158, `1f734c42610b11f7a75dcd5f48b544fea3ff36b7480f925488fe99f72fd19d16` |
| `widget/SupportDeskGMCallWidget.sd.form` | 7463, `529e230789fbedd1f206e88f7dc0d8a77a87ccb23a07f350e83602f0ce148b68` | 7455, `4df07a3700989f0242479a2a62f2002384328184826076be63ab46c3dcb707be` |
| `widget_c/SupportDeskGMCallWidget.form` | 7003, `cebeb967ab97692bcd5abf8fa00ef932cc9749b833555e4a070ee8d58e289b2d` | 6995, `5af7b8fa6834cf763df5a8f8014d29da9e11d2f6d06484b360068bf0f8de5a8e` |
| `common/COMBasisLabel.tpl` | 3612, `06fceb84b53604b04a8c5f66c6e6899f425389d003795ddf9079081b9d940e83` | 3604, `88dc2e1de05802b80c478a2c0faacc3630fe14059e607855a4512cab22857a0b` |
| `common/COMBasisLabel.sd.tpl` | 3630, `ee4b10b3b67827a067283710955a7e8353bfcdb2cd83492065d7a4c40df77bd4` | 3622, `b4bbce23a56af52e60bfaf86c2cc0f86066e99ca8ba1e123265cc0d735023c5f` |
| `common_c/COMBasisLabel.tpl` | 3604, `8364b93b9e3a3c285ee59472b801691f5c6dc1f214032514b6f549e73f3e8c62` | 3596, `7ca2dc1b5cb41c3b73264d5f0efe64c2bec12e0e2a20cad3eb009a5dc060f807` |

Use the [SQWT resource extractor](https://github.com/XIVLegacy/xivl-tools/blob/f2a9a2b5a6a4c450458db7a493c25fcdcd70aca0/docs/resource-extraction.md#extract-one-resource)
with `--as sqwt`. Compare the source and `payloads/decoded.xml` identities,
then compare the named template elements and their attributes in each XML
tree. Keep the exports private.

## Category template

Each `Window_SupportDeskGMCallWidget` selects its corresponding dictionary
from the table above. The `ComboBox_Kind` owner selects
`ControlTemplate_ComboBox`, has width 536, and declares `Text=@3864`.
Its eight inline `ComboBoxItem` children are named `Kind_1` through `Kind_8`
in that order. Each child selects `ControlTemplate_ComboBoxItem`. None of
the eight has a `Content` value or authored child.

The HD owner selects `COM_basis`. The SD owner selects `COM_basis_sd` and
declares height 24 and `MaxDropDownHeight=196`. The controller owner selects
`COM_basis` and declares `IsEnabled=False`.

The three dictionaries' `ControlTemplate_ComboBoxItem` definitions have
identical XML element and attribute structures. A setter applies
`IsTabStop=False` to the item. Its only visual is `Button_XXX`, styled
`BTN_basis_listboxSelect`, with horizontal content alignment Left,
margin 0, minimum height 20 and minimum width 100. The Button's one-way
binding reads `Content` from its templated parent.

The declarations establish the initial category owner and rows. They
leave the populated labels, effective focus and support submission to
their runtime consumers.

## HD message fields

The HD form also imports `widget/SupportDeskWidget.tpl`. The installed
container is 2037 bytes with SHA-256
`d5f0cf2a64849373d100bcbf1803d8000ce9e19e23091565718aef76b70c254f`.
Its decoded XML is 2029 bytes with SHA-256
`2d86ead15afbddb4725f305346b73f27843216a23f87b1d915f261a564d8fe5a`.

`TextBox_Header` and `TextBox_Content` both select
`ControlTemplate_TextBox` and `TEB_basis_input`. Their width is 536 and
both omit a local text value. The header declares `MaxLength=96b`.
The content field is 198 high and declares `MaxLength=1800b`, `Wrap`,
`AcceptsReturn=True`, `AcceptsTab=True` and `AutoWordSelection=True`.
It disables the horizontal scrollbar and sets the vertical scrollbar
to `Auto`.

The selected TextBox template has one empty `ContentPresenter`. Its
single `LostFocus` event action requests `UILuaCommands.LostFocus`
without an explicit target or parameter. These declarations describe
initial inputs and the named event. They leave the live focus and
submission paths to their consumers.
