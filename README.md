# SwiftCenter

## Overview

A simple Swift UI package to center views horizontally and vertically.

### Installation

- In Xcode, go to `File` > `Add Packages...`
- Paste git url `https://github.com/dotsehyde/SwiftCentre.git` in search bar

```swift
import SwiftCenter
import SwiftUI

struct ContentView: View {
    var body: some View {
     
            Text("Hello, World!")
               .frame(width: 200, height: 200)
               .centerHorizontally()
               .centerVertically()
    }
}
```

