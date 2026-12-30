# Action Equip selector declarations

The standard HD ActionEquipWidget of retail build `2012.09.19.0001`
selects an action ListBox template with triggers and no visual content.
Its category ComboBox selects a separate template with a named popup and
an installed data template for its rows. These are `client_extraction` findings.

## Input identity

Paths are relative to `client/sqwt`.

| Input | Installed bytes and SHA-256 | Decoded XML bytes and SHA-256 |
| --- | --- | --- |
| `widget/ActionEquipWidget.form` | 33340, `232d5ccc89e9d0017cd1bfdfbb1b534ab66ff326109dcfa21b428fae7a9a5d2d` | 33332, `8ca153d9772bba5ed58da0c187389ac4e53ad91bb2de5da3a974d7dea3da19e8` |
| `widget/ActionEquipWidget.tpl` | 11515, `99daa7c99f788783685d1ed67bc53bd392ad5202efce2a84c72a6e730d593bc2` | 11507, `319c6b074f9f481da94881c8a6375c85d1f397180c626cedb2187f54b181fec3` |
| `common/WINBasisWithTitle.tpl` | 7175, `636d5dd7dbdb0b9d12b08cea875ee0bde729a1e9de9c1cd58eea2d7f66d06daa` | 7167, `93c745038827c5608f09f4aeb2b4186c06138f8f7f7d45c0a2a2483faf11f88b` |

Use the [SQWT resource extractor](https://github.com/XIVLegacy/xivl-tools/blob/f2a9a2b5a6a4c450458db7a493c25fcdcd70aca0/docs/resource-extraction.md#extract-one-resource)
with `--as sqwt`. Compare the source and `payloads/decoded.xml` identities.
Parse the XML by local tag and attribute name and keep the exports private.

## Action list

The root `Window_ActionEquipWidget` selects `common/default.style` and
`ControlTemplate_Window_WINBasisWithTitle`. Its dictionary merges
`common/WINBasisWithTitle.tpl` before `widget/ActionEquipWidget.tpl`. It
then declares the empty `SqwtXmlDataMaker` entries `XmlData` and
`XmlData_ComboBox`. The first maker has name `SkillList` and XPath `/Skill`.
The other has name `ComboBox` and XPath `/ComboBox`.

The form's `ListBox_ActionCommandList` binds one way to `/Skill` through
`XmlData`. It has no inline rows. Its width is 340, height and minimum
height are 480, horizontal scrolling is disabled and `IsTabStop` is false.
It selects `LIB_basis`, `Style_ListBox`, `DataTemplate_AbilitySelect` for
its items and `ControlTemplate_ListBox` for itself.

`ControlTemplate_ListBox` has a single `ControlTemplate.Triggers` child.
The two event triggers in order are `MouseEnteredItem` and `AnchoredItem`.
They dispatch `UILuaCommands.EnterSelectorMouseFocus` and
`UILuaCommands.EnterSelectorKeyboardFocus` respectively. Each trigger has
one action whose parameter binds one way to `TemplatedParent.Name`.
Neither trigger specifies a source filter or action target.
`Style_ListBox` declares a separate `Selection` event action that calls
`UILuaCommands.Selection` without a parameter.

`DataTemplate_AbilitySelect` carries the 40-high `Button_List`, which
names `UILuaCommands.Operate`. Its row bindings include `@SkillIcon`,
`@IconVisibility`, `@ActionName`, `@ListStyle`, `@CostTitleVisibility`,
`@ActionCost` and `@CostVisibility`.

## Category selector

`ComboBox_CategorySelection` precedes the action list, selects `COM_basis`,
and caps its dropdown at 464. It binds one way to `/ComboBox` through
`XmlData_ComboBox`. It selects `ControlTemplate_ComboBox_SkillCategory`
and `DataTemplate_ComboBoxItem_Skill`.

The template's first trigger sends `UILuaCommands.Selection` for a
`Selection` event filtered to `ComboBox`. The second dispatches
`ComboBox.OpenDropDown` on `ApplicationCommands.Operate`. Its `DockPanel`
contains the two toggles `PART_DropDownButton` and
`PART_DropDownButton_Text`, and the popup `PART_Popup`. Both toggles and
the popup bind their open state two way to `TemplatedParent.IsDropDownOpen`.
The nested `PART_Label` TextBlock binds its text one way to the owner and
declares a left-click binding for `ComboBox.OpenDropDown`.
The popup declares Escape for `ComboBox.CloseDropDown`. Its nested
`PART_ListBox` selects `Style_ListBox_Commands`, which declares
`UILuaCommands.Cancel` -> `ComboBox.CloseDropDown` on its templated parent.

The installed `PART_Popup` attribute strings `PlacementTarget` and
`MaxHeight` omit the final closing brace of their outer binding expressions.
The latter names `TemplatedParent.MaxDropDownHeight`. The XML still parses.
The attribute spellings alone leave native binding acceptance unresolved.

`DataTemplate_ComboBoxItem_Skill` carries the 24-high `Button_Skill` with
minimum width 100. The row binds its enabled state to `@ItemEnable`, its
icon to `@SkillIcon` and its caption to `@Name`. These declarations cover
the standard HD form and leave the SD and controller variants unmeasured.
