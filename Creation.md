To create instance of `StatusAlert` call `instantiate` method

```swift
public static func instantiate(withImage image: UIImage?,
                               title: String?,
                               message: String?,
                               canBePickedOrDismissed: Bool = false) -> StatusAlert
```

> **NOTE**
>
> At least one of optional image, title or message should not be nil, otherwise alert will not be shown.

## Parameters

### Image

Optional, should be 90x90 for @1x size. Displayed on top of alert.

### Title

Optional, displayed under image (if present) or on top of alert.

### Message

Optional, displayed at the bottom of alert, under title and image.

### Can be picker or dismissed

Default `false`. Determines whether alert can be picked by long tap to delay dismissal and tap to be dismissed. If `false` controls beyond alert will receive touch events.