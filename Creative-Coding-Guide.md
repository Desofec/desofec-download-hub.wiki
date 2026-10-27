## Overview

Creative coding blends art and programming to create visual, interactive, and generative designs.

It is ideal for:

- Visual experiments
- UI prototypes
- Educational demos
- Artistic simulations
- CAD-adjacent visualizations

## Basic Setup

creative.init("canvas")

creative.size(800,600)

creative.background("#111")

## Drawing Shapes

creative.circle(200,200,80,color="#FF00FF")

creative.rect(300,300,120,60,color="#00FFFF")

creative.line(0,0,800,600,color="#FFFFFF")

## Animation Loop

creative.animate(() => {
    creative.clear()
    creative.circle(mouse.x, mouse.y, 40, color="#FF8800")
})

## Generative Patterns

for (let i = 0; i < 200; i++) {
    creative.circle(
        creative.random(0,800),
        creative.random(0,600),
        creative.random(5,40)
    )
}

## Combining CAD + Creative Coding

let mesh = cad.toMesh("models/bracket_v2.step")

creative.drawMesh(mesh, style="wireframe")

## Troubleshooting

- Canvas not showing
- Animation lag
- Colours incorrect
- Mesh not visible

## Advanced Techniques

- Particle systems
- Perlin noise
- Shader rendering
- Audio-reactive visuals
- ML-driven artwork

## Continue With

- ML Workflow Example
- CAD Automation Example
- Simulation Pipeline Example