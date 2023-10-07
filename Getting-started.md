## Add a model into your scene

```Swift
CreamyView {
    Mesh(source: .obj("coin", shouldGenerateNormals: false)) {
        MatcapMaterial(name: "metal")
    }
}
```

## Combine multiple materials

```Swift
CreamyView {
    Mesh(source: .obj("coin", shouldGenerateNormals: false)) {
        ColorMaterial(color: .init(r: 84.0 / 255.0,
                                   g: 84.0 / 255.0,
                                   b: 92.0 / 255.0))
        MatcapMaterial(name: "matcap2")
            .blend(.screen, 0.23)
        MatcapMaterial(name: "matcap")
            .blend(.overlay, 1.0)
        FresnelMaterial(color: .white,
                        scale: 2.75,
                        intensity: 14.0)
            .blend(.normal, 0.6)
    }
}
```

Every new layer of material is applied on top of the previous layers with a specified blend mode.

## Resize the model to fit the view

```Swift
Mesh(source: .obj("coin", shouldGenerateNormals: false)) {
    MatcapMaterial(name: "metal")
}
.resizable()
.scaledToFit()
.padding(40.0)
```

## Adjust model position and rotation

```Swift
Mesh(source: .obj("coin", shouldGenerateNormals: false)) {
    MatcapMaterial(name: "metal")
}
.offset(x: -110.0)
.rotation(
    .degrees(degree),
    axis: (1.0, 0.0, 0.0)
)
```

## Animate position/rotation change

```Swift
struct CoinView: View, Animatable {
    var degree: Double
    
    var animatableData: Double {
        get { degree }
        set { degree = newValue }
    }
    
    var body: some View {
        CreamyView {
            Mesh(source: .obj("coin", shouldGenerateNormals: false)) {
                MatcapMaterial(name: "metal")
            }
            .rotation(
                .degrees(degree),
                axis: (1.0, 0.0, 0.0)
            )
        }
    }
}
```