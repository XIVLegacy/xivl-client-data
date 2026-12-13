# Mining and felling power gauge sweep declarations

This finding records static client extraction from an owner-supplied 1.23b
install. The files do not independently establish the executable build
identity. Identified input files and decoded documents are restricted inputs
and are not distributed here.

## Source identity and reproduction

The files are under `client/sqwt/widget/`.

| Basename | Input bytes | Input SHA-256 | Decoded bytes | Decoded SHA-256 |
| --- | ---: | --- | ---: | --- |
| `MiningInputWidget.tpl` | 19905 | `0bcba8a38d7b0b333ad23e1fae2ab6e14807c3830ae30f3ce1fcc7c17ae575de` | 19897 | `75060f5acfb4641c182261709bae18cd990eb81637b2bb007ffdc54e1ed0eb96` |
| `MiningInputWidget.sd.tpl` | 16384 | `1cda75b52785533d1667c94c72afcb5ca58e50193c79584661e015494f0d0c25` | 16376 | `932cf139ae7396a512da1c8350393cf21af78ea0c56154be27a8ce63a04472e1` |
| `FellingInputWidget.tpl` | 20305 | `b2beb2e26460a5fb7af05115b693b575b0fe1b1f8aaa8f72ce78afb0ce2a5fb5` | 20297 | `bfe944000e85a87c0fdfafeebfbe2242dd82982f5e2ea924b81bb80c5cd0f7ef` |
| `FellingInputWidget.sd.tpl` | 16300 | `1efc2127f8332ff650d9a1dd0db8dcb0ab50fc55ba8abe39f85cb4ab088cfb3b` | 16292 | `da653d1a9909173d834f45abf371f37b872aaee5653033e920c5baa316eb3d07` |

The container recipe and decoder are the ones named in the
[ActionGauge finding](sqwt-action-gauge-structure.md#source-identity-and-reproduction).

## Power template

The mining files declare a `ControlTemplate` with key `TemplateControl_Power`.
The felling files use key `ControlTemplate_Power`. Both have target type
`Label`. The HD and SD command triggers of each widget declare the same
animations. All times below are declared attribute values.

The `SQWTDesignCommands.PowerStart` trigger begins a storyboard named
`PowerAnime` with these sweep animations. A dash marks an absent attribute.

| Widget | Order | Animated property | From | To | Duration | Begin time | Repeat | AutoReverse |
| --- | ---: | --- | ---: | ---: | --- | --- | --- | --- |
| Mining | 1 | `RenderTransform.ScaleX` | 0 | 1 | `0:0:1` | `0:0:0.1` | Forever | True |
| Mining | 2 | `RenderTransform.ScaleY` | 0 | 1 | `0:0:1` | `0:0:0.1` | Forever | True |
| Felling | 1 | `RenderTransform.AngleZ` | - | -45 | `0:0:0` | - | - | - |
| Felling | 2 | `RenderTransform.AngleZ` | -45 | 45 | `0:0:1.5` | `0:0:0.1` | Forever | True |

`Order` is the declaration order. The mining trigger sets the render origin to
`0.5,0.5` and the felling trigger to `0,0.5`.

Both templates also declare:

- `SQWTDesignCommands.PowerStop`, which stops `PowerAnime`
- `SQWTDesignCommands.PowerGrayOutStart`, which fades `Label_Power` out and
  `Label_PrePower` in over `0:0:0.2`
- `SQWTDesignCommands.InitializationPower`, which hides both labels and resets
  the swept property to scale 0 for mining and to -45 degrees for felling

## Limits

These are declarations. They establish no command delivery, frame timing, or
the value the client reads back when the player stops the gauge.
