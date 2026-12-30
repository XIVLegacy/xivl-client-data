# User macro editor tab and title declarations

These are `client_extraction` findings from the standard HD
`client/sqwt/widget/UserMacroEditWidget.form` of retail build
`2012.09.19.0001`. The root is `Window_UserMacroEditWidget`. The SD form and
the icon-list child are outside this finding.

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

## Boundary

Effective style resolution, native template construction, FontStretch
interpretation, MaxLength units and title editing need evidence from their
respective consumers.
