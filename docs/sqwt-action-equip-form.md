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

## English parameter captions

`TextBlock_ProductionAbilityTitle` declares the bare reference `@10209`.
`TextBlock_PropertyTitle` declares `@10210`. Neither reference supplies an
argument. Both English rows of `xtx/_text_ui` contain a `0x28` sheet token
naming `xtx/text_paramName`, with row operand `0xE8` applied to argument
index 1 and literal logical field 1. Use the English block inputs pinned
in [Parley ability text labels](parley-ability-text-labels.md#selected-english-labels-and-help-wording)
and inspect logical field 1 in the two rows above. Each decoded cell is
27 bytes with SHA-256
`23a36345eb29ededa70ff206ac6cff5b05bd4c6ac65069894494913fe5ebf705`.
A lossless rich-string parse and re-encode preserves that digest. Keep the
decoded strings private.

The English client-mode definition of `xtx/text_paramName` is definition
ordinal 1. Its physical columns are both `str`, with logical fields 1 and 5.
The first block declares start 0 and count 822. Its enable list starts at
row 1 with count 12 and the first three offset ends are 0, 24 and 48.
Row 0 has no enabled range or data span. Row 1 has both fields.

| Resource | Bytes | SHA-256 |
| --- | ---: | --- |
| Definition `0x0B45007B` | 2430 | `e39883a03796adb53324b3c0117fe4e40affeebb3505b2c2a4556564784debc3` |
| Data `0x0B45099A` | 2701 | `a29cb3029280f602bf3a0dfd2ae0af529b8c2a436fe4083669349a79802cfc0e` |
| Enable `0x0B45099B` | 240 | `73ca92367a2676041d675d74b842e51ba82ebd7a9661408cb9de583ab9d347c3` |
| Row offsets `0x0B45099C` | 3288 | `6a96bc1af87ede91115e5da6c23eb23837ce2b9fde991991488ec957a8ec94e0` |

## Initial battle command icons

The HD form declares 30 `Button_BattleCommand` controls, numbered 1
through 30. Each selects `ControlTemplate_Button_BattleCommand`. The
selected template's `IconControl_CommandIcon` is 46 by 46, declares
`IconDatas=0`, and sits inside a clipped 32 by 32 Border. The distinct
`IconControl_CommandBase` also declares zero and starts collapsed.

The [native icon resource calculation](https://github.com/XIVLegacy/xivl-decomp/blob/b8685a90a7d66f4b5c742c05d424e17cd8ff04e2/docs/resource/sqwt-icon-control-textures.md#observed-numeric-input-and-resource-resolution)
resolves zero to `0x1C590000`. The installed `data/1C/59/00/00.DAT` is
10944 bytes with SHA-256
`cca17192728876b95650497ed4e98dada34e223b0aeb37781d8af14f49d7abce`.
The 128 by 128 DXT1 top mip decodes to a red cross with the word
`Undefined`. Its decoded RGBA SHA-256 is
`f2f56e5d7a475406a0b73802c76199e9fc9a07304f1d3d7da2807b2fd6073a4c`.
Use the resource extractor's `--preview-png` option to verify the local
asset. The declaration and texture identify the initial placeholder.
The populated action state depends on its runtime input.
