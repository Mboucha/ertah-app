# Component specs

Build specs read from Figma **Ertah app 27** on 2026-12-30. Token names are the `ErtahColors`, `ErtahSpacing` and `ErtahRadius` fields in `packages/ertah_design_system`.

## Bottom bar (labelled)

[Mobile/Bottom nav](https://www.figma.com/design/oIMhGYwGltjjk0Kz6p8ZnL/Ertah-app-27?node-id=17-300) `17:300` · [tab item](https://www.figma.com/design/oIMhGYwGltjjk0Kz6p8ZnL/Ertah-app-27?node-id=17-199) `17:199` · [icons](https://www.figma.com/design/oIMhGYwGltjjk0Kz6p8ZnL/Ertah-app-27?node-id=1044-51541) `1044:51541`

This is the bar to build. [Bottom navigation · Floating](https://www.figma.com/design/oIMhGYwGltjjk0Kz6p8ZnL/Ertah-app-27?node-id=1044-51275) is saved for later and isn't used on any screen.

| Part | Spec |
|---|---|
| Bar | 312×64, centred, 24 from the screen bottom. `bgSurface`, border 0.5 `borderDefault`, radius `full`, padding and gap `s8`. Shadow in `#E2E8F0` at 60%: 0/8, blur 10, spread −6, and 0/20, blur 25, spread −5. This is larger than `ErtahShadows.card` and has no token yet |
| Fade behind the bar | Full width, 88 high, background blur 8, white at 30% fading to transparent. In dark mode the fade is dark. It is a raw gradient, not a token yet |
| Tab | 68×48, radius `full`, 22px icon, gap `s6`, 10px label with 100% line height |
| Tab widths in English | 64, and 80 for Subscriptions |
| Default tab | Icon `iconSecondary`, label `textSecondary`, Regular |
| Active tab | Pill `actionPrimarySubtle`, icon and label `textLink`, Medium |

| Tab | Arabic | English | Icon |
|---|---|---|---|
| Home | الرئيسية | Home | `tab-home.svg` |
| Operations | العمليات | Operations | `tab-operations.svg` |
| Subscriptions | الإشتراكات | Subscriptions | `tab-subscriptions.svg` |
| Account | الحساب | Account | `tab-account.svg` |

The order follows the text direction, so Home is on the right in Arabic and on the left in English. The icon is the same for the default and active states; only the colour changes. There is no 10px text style in the tokens.

## Service icons

[Service icons](https://www.figma.com/design/oIMhGYwGltjjk0Kz6p8ZnL/Ertah-app-27?node-id=57-1046) `57:1046` · [Service icon tile](https://www.figma.com/design/oIMhGYwGltjjk0Kz6p8ZnL/Ertah-app-27?node-id=57-1036) `57:1036` · [Service tile](https://www.figma.com/design/oIMhGYwGltjjk0Kz6p8ZnL/Ertah-app-27?node-id=18-309) `18:309`

SVGs are in `packages/ertah_design_system/assets/icons/service/`, 24×24. The glyph fills its tile with a 4px inset, so it is 32px in the 40px tile on the Service tile.

| Service | File | Tile background | Icon colour |
|---|---|---|---|
| nfp | `icon-service-nfp.svg` | `actionPrimarySubtle` | `actionPrimary` |
| ifp | `icon-service-ifp.svg` | `brandPrimarySubtle` | `textBrand` |
| installments | `icon-service-installments.svg` | `accentCyanSubtle` | `accentCyan` |
| towing | `icon-service-towing.svg` | `statusAttentionSubtle` | `statusAttention` |
| specs | `icon-service-specs.svg` | `actionPrimarySubtle` | `actionPrimary` |
| mojaz | `icon-service-mojaz.svg` | `serviceMojazSubtle` | `serviceMojaz` |
| workshop-report | `icon-service-workshop-report.svg` | `actionPrimarySubtle` | `actionPrimary` |
| wash | `icon-service-wash.svg` | `brandPrimarySubtle` | `textBrand` |
| plate-search | `icon-service-plate-search.svg` | `actionPrimarySubtle` | `actionPrimary` |
| reminder | `icon-service-reminder.svg` | `statusAttentionSubtle` | `statusAttention` |
| parts | `icon-service-parts.svg` | `accentCyanSubtle` | `accentCyan` |
| einvoice | `icon-service-einvoice.svg` | `statusAttentionSubtle` | `statusAttention` |
| jobcard (waiting for approval) | `icon-service-jobcard.svg` | `brandPrimarySubtle` | `textBrand` |
| parking (waiting for approval) | `icon-service-parking.svg` | `actionPrimarySubtle` | `actionPrimary` |

The SVGs carry a placeholder grey and are drawn with fills, not strokes. Tint them with a color filter:

```dart
SvgPicture.asset(
  'assets/icons/service/icon-service-ifp.svg',
  package: 'ertah_design_system',
  width: 32,
  height: 32,
  colorFilter: ColorFilter.mode(context.ertahColors.textBrand, BlendMode.srcIn),
);
```

`flutter_svg` is an app dependency; this package doesn't add it. Payments uses the installments icon. Service icons don't mirror in English.

## Home by subscription state (in review)

Design is waiting for review, so treat this as a preview.

| Screen | State | What differs |
|---|---|---|
| [HM-03](https://www.figma.com/design/oIMhGYwGltjjk0Kz6p8ZnL/Ertah-app-27?node-id=1040-3028) | Subscribed | Blue badge beside the workshop name; blue badge on subscriber services |
| [HM-04](https://www.figma.com/design/oIMhGYwGltjjk0Kz6p8ZnL/Ertah-app-27?node-id=1040-3062) | All services, subscribed | Blue badge on the same services |
| [HM-05](https://www.figma.com/design/oIMhGYwGltjjk0Kz6p8ZnL/Ertah-app-27?node-id=1041-4198) | Registered, no subscription | No badge beside the name; subscribe strip under the promos; grey badge on subscriber services |
| [HM-06](https://www.figma.com/design/oIMhGYwGltjjk0Kz6p8ZnL/Ertah-app-27?node-id=1041-5308) | Popup | Opens from a locked service: subscribe now, or later |

Subscriber services are e-invoicing and customer reminder. Each service will need a locked or active state from the workshop's plan. [Home top bar](https://www.figma.com/design/oIMhGYwGltjjk0Kz6p8ZnL/Ertah-app-27?node-id=878-26005), [Service badge](https://www.figma.com/design/oIMhGYwGltjjk0Kz6p8ZnL/Ertah-app-27?node-id=878-25935) and [Subscribe strip](https://www.figma.com/design/oIMhGYwGltjjk0Kz6p8ZnL/Ertah-app-27?node-id=878-26012) are still on the Playground page, not in the Design System.
