# User macro editor and icon chooser declarations

These are `client_extraction` findings from the standard HD
`client/sqwt/widget/UserMacroEditWidget.form` of retail build
`2012.09.19.0001`. The root is `Window_UserMacroEditWidget`. The icon chooser
section identifies its own HD input. The SD forms are outside these findings.

## Source identity and reproduction

| Input | Bytes | SHA-256 |
| --- | ---: | --- |
| `widget/UserMacroEditWidget.form` | 31843 | `31905dcee229640cbc863a606189e6e86c2be6dd2f0bf773f1bdc604378b0a34` |
| Exact decoded XML | 31835 | `a54ce2216dda6f4d533a5272fa55ba128b450da37f5c2d9d0e7fde3cfbd34254` |

The retained extraction manifest identifies `xivl` version `0.1.0` with
`commit: null`. The original file and the decoded payload were checked
against these sizes and hashes. The decoded payload was parsed with Python
standard-library `xml.etree.ElementTree` without reserializing it.

Use the named input with the
[xivl resource extractor](https://github.com/XIVLegacy/xivl-tools/blob/f2a9a2b5a6a4c450458db7a493c25fcdcd70aca0/docs/resource-extraction.md#extract-one-resource).
Keep the export and its decoded payload private.

```text
xivl extract-resource <install>/client/sqwt/widget/UserMacroEditWidget.form --output <private-output> --as sqwt
xivl verify-extraction <private-output> --source <install>/client/sqwt/widget/UserMacroEditWidget.form
```

Parse `payloads/decoded.xml`, compare the root local tag and Name, then
select the exact named elements below. Read the listed attributes as raw
strings and distinguish an absent attribute from an empty one.

## Tab declarations

| Element | Name | `KeyboardNavigation.DirectionalNavigation` |
| --- | --- | --- |
| `TabItem` | `TabItem_Ctrl` | `None` |
| `TabItem` | `TabItem_Alt` | `None` |

Both elements declare `Focusable=False`, `SqwtStyle=TBI_basis`, and hold one
`StackPanel` content child. These are declarations, without a claim about
keyboard routing or focus delivery.

## Title-input declarations

| Element | Name | `FontStretch` | `MaxLength` | `SqwtStyle` | `Style` | `Template` |
| --- | --- | --- | --- | --- | --- | --- |
| `TextBox` | `TextBox_ChatInput_UserMacroTitle` | `Auto` | `16` | `TEB_basis_input` | StaticResource `Style_TextBox` | absent |
| `TextBox` | `TextBox_ChatInput_UserMacroTitle_Copy` | `Auto` | `16` | `TEB_basis_input` | StaticResource `Style_TextBox` | absent |

Both declare `CaretIndex=0`, `CharacterCasing=Normal`, `Anchor=None`,
`Padding=2`, and `Margin=1`. Neither has a Text attribute, child element,
Template property element, or local FontSize, FontStyle, FontType or
FontColor attribute.

Their root declares `FontSize=13`, `FontStyle=Normal` and `FontEdge=True`.
No intervening ancestor declares those font attributes. The Copy field has
an ancestor Grid with `Visibility=Collapsed`. These facts do not establish
effective inherited values, current visibility or computed geometry.

## Icon title bounds

The HD macro editor merges `widget/UserMacroEditWidget.tpl`. Its declared
`Button_SelectedIconDisplay` is 48 by 48 and selects
`ControlTemplate_Button_SelectedIconDisplay`. The first Ctrl cell
`Button_Ctrl_1_1` selects `ControlTemplate_Button_MacroCommand`.

Both Button templates contain a `TextBlock_MacroTitle`. Read the named
element under each template in the decoded dictionary.

| Template key | Width | Margin | HorizontalAlignment | VerticalAlignment | ClipToBounds |
| --- | ---: | ---: | --- | --- | --- |
| `ControlTemplate_Button_MacroCommand` | 36 | 1 | Left | Top | True |
| `ControlTemplate_Button_SelectedIconDisplay` | 44 | 1 | Left | Top | True |

The template input is 2966 bytes with SHA-256
`4632303782d71f4775d1f6940af651ac8a5207e6f83144d9e976deba01a87595`.
The decoded XML is 2958 bytes with SHA-256
`8d1f9513327ee337ce83f24110be7ccaca6a72d51dee97866d1cee940b9b6514`.
Replay the same extraction and verification steps against the template
input. The declarations identify the authored bounds and clip flag.
The arranged rectangle and the clip applied to a text draw depend on the
consumer.

## Icon chooser pager declarations

The HD `widget/UserMacroIconListWidget.form` has root
`Window_UserMacroIconListWidget`. Its merged dictionaries are
`common/WINBasis.tpl` and `widget/UserMacroIconListWidget.tpl`.

| Input | Bytes | SHA-256 |
| --- | ---: | --- |
| `widget/UserMacroIconListWidget.form` | 10021 | `b8efa916922486c3cf83b5b1c7061c65bb6f39c3397a4f123abc408686b5588c` |
| Exact decoded XML | 10013 | `00bb1943217021b0d7aa25e88882f7d70126370c4143f2ac3368eba58c5c76a3` |

Apply the same extraction, verification, and XML parsing steps to this file.
The extraction manifest also identifies `xivl` version `0.1.0` with
`commit: null`.

| Button name | `SqwtStyle` | `PadBinding.PadAction` | `KeyBinding.Key` |
| --- | --- | --- | --- |
| `Button_Left` | `BTN_basis_previous` | `LLeft` | `Left` |
| `Button_Right` | `BTN_basis_next` | `LRight` | `Right` |

Each pager button has `Command=UILuaCommands.Operate` and `Anchor=None`.
Its sole child is an attribute-free `Button.InputBindings` containing the
listed `PadBinding` followed by the listed `KeyBinding`. Both are leaves
with `Command=UILuaCommands.Operate`, `IsRepeat=True`, and their respective
gesture attribute. The buttons have no Content attribute or visual child.

The same Grid holds `TextBlock_PageNumber`, `TextBlock_Slash`, and
`TextBlock_PageMax` in columns 1 through 3. All three declare
`SqwtStyle=TBL_null`, `FontStyle=Italic`, `FontStretch=Auto`,
`IsTabStop=False`, and `IsHitTestVisible=False`. The slash has `Text=@227` and
width 8. Both number fields omit Text and have width 28.

There are 25 icon buttons, `Button_Icon_1` through `Button_Icon_25`, each
selecting `ControlTemplate_Button_Icon` and declaring `SqwtStyle=BTN_null`
and `Command=UILuaCommands.Operate`. `Button_Close` declares `Content=@1318`
and the same command. These declarations establish the form shape. Page
population, gesture dispatch, icon choice, and close behavior depend on
the consumers.

## Icon chooser cell template

The 25 icon Button declarations are leaves and omit `CommandParameter`.
Their selected `ControlTemplate_Button_Icon` comes from
`widget/UserMacroIconListWidget.tpl`.

| Input | Bytes | SHA-256 |
| --- | --- | --- |
| `widget/UserMacroIconListWidget.tpl` | 660 | `76db92bf9b56b1f69a50bb1f63efea79f7ecd7993203c0ec1585b8725749c5ff` |
| Exact decoded XML | 652 | `09ffc0fd51ed0434d014732220b303c404cc71e28b7c730598ccafc7861a7829` |

Reproduce the identity and declarations with the extraction procedure above.
The template sets the owning Button's `IsTabStop=False` and `Anchor=None`.
Its Grid declares horizontal Center and vertical Top alignment and holds
these controls in order.

| Control | Size | Local properties |
| --- | --- | --- |
| `IconControl_Icon` | 32 by 32 | `IconDatas=0`, `IsHitTestVisible=False` |
| `Label_HoverEffect` | 32 by 32 | `SqwtStyle=LAB_basis_iconHoverEffect`, `IsTabStop=True` |

These declarations distinguish the icon image and hover label. Effective
hit geometry and recipient depend on the native consumers.

## Boundary

Effective style resolution, native template construction, FontStretch
interpretation, MaxLength units and title editing need evidence from their
respective consumers.
