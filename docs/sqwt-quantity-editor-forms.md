# Craft and trade quantity editor declarations

The standard HD CraftEditWidget and TradeEditWidget of retail build
`2012.09.19.0001` both import the ComboBox dictionary. Their form trees
contain quantity controls and select no ComboBox or ComboBoxItem template.
These are `client_extraction` findings.

## Input identity

Paths are relative to `client/sqwt`.

| Input | Installed bytes and SHA-256 | Decoded XML bytes and SHA-256 |
| --- | --- | --- |
| `widget/CraftEditWidget.form` | 10828, `88a1c1fe4ffaa1352f57d3c85172278a8282638b2cc60b4ac349d879daf35fc6` | 10820, `fa7341b14498e4fe6b279c7de2c90acceed2a00f57491a324e136e49dfb485e1` |
| `widget/TradeEditWidget.form` | 12320, `6153851329d6496bb1619819c197ff0a89c085ed452dc07d5638fa507a135e73` | 12312, `eb6e0a2e327f2ba5b45a0e136b6e9ce7924cb07f635052a84f03125dc18c7044` |
| `common/COMBasisLabel.tpl` | 3612, `06fceb84b53604b04a8c5f66c6e6899f425389d003795ddf9079081b9d940e83` | 3604, `88dc2e1de05802b80c478a2c0faacc3630fe14059e607855a4512cab22857a0b` |
| `common/LABBasisNumberInputBox.tpl` | 1059, `91c6aec1f2c3445faad6570d934eb4392afcd0aabdff36ae8cfbc69a48d269af` | 1051, `546672a02cb526a810bbe191a574832499b3208ff294df5940c184fb3e729922` |

Use the [SQWT resource extractor](https://github.com/XIVLegacy/xivl-tools/blob/f2a9a2b5a6a4c450458db7a493c25fcdcd70aca0/docs/resource-extraction.md#extract-one-resource)
with `--as sqwt`, then run `verify-extraction` with the original file as
`--source`. Compare the source and `payloads/decoded.xml` identities.
Parse the XML by local tag and attribute name. Keep the exports private.

## Form selections

Each form merges `common/COMBasisLabel.tpl`, `common/WINBasis.tpl`, and
`common/LABBasisNumberInputBox.tpl`. The first dictionary declares
`ControlTemplate_ComboBox` and `ControlTemplate_ComboBoxItem` for those
respective target types. Neither form has an element of either target
type or refers to either key.

Each number field is a `CustomControl` of type `NumberInputBox`, with no
local Style or Template. Its enclosing Label selects
`ControlTemplate_Label_NumberInputBox` from the last dictionary.

| Form root | Label | Number field | HorizontalAlignment |
| --- | --- | --- | --- |
| `Window_CraftEditWidget` | `Label_NumberInput` | `CustomControl_NumberInput` | Left |
| `Window_TradeEditWidget` | `Label_NumberInput` | `CustomControl_NumberInput` | Left |
| `Window_TradeEditWidget` | `Label_NumberInput_2` | `CustomControl_NumberInput_Gil` | Right |

Both forms put their item field under `Grid_ButtonArea`. Trade puts its gil
field under `Grid_NumberInput_Gil` inside `Grid_GilInput`. The declarations
identify the form's static selections. Widget scripts and the native
consumers determine current visibility and input behavior.
