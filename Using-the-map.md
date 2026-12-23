Open the map with **Open map** in the Review view, or by clicking the status bar item at the bottom.

![The map](images/overview.png)

## Read it

| You see | It means |
|---|---|
| Cube | Compute: a workload, function or server |
| Cylinder | Data store |
| Stacked plates | Queue, API gateway or other integration |
| Flat hexagon | Network: load balancer, service, endpoint |
| Double pyramid | Security service |
| Figure | Person or external actor |
| Framed area | Trust boundary: account, network, subnet, cluster, namespace |
| Solid line with arrow | A request, pointing from the caller |
| Dashed line | Logs or telemetry |
| Moving dots | Which way the data travels |
| ◆ ▲ ■ ● ○ | Critical, High, Medium, Low, Info |

**"up to High"** means the facts that would settle it are missing.

## Move around

| To | Do |
|---|---|
| Move an object | Drag it |
| Move a whole zone | Drag its title |
| Rotate | Drag empty space, or use the arrow keys after clicking the map |
| Pan | Shift-drag, or drag with the right button |
| Zoom | Scroll, or the **+** and **−** buttons |
| Straighten the view | **Top view** or **3D view** |
| Undo your moves | **Reset layout** |

Positions are saved in `layout.json` next to the review.

## Details of one object

Click an object or a zone title. The panel lists its properties, the connections into it, the data it
holds and its threats. Click a property to change it. **Esc** or **×** closes the panel.

![Details panel](images/object-details.png)

## Colour by

The first menu chooses what colour means: **risk**, **data class**, **missing facts** or a **plain
hologram**.

![Coloured by missing facts](images/missing-facts.png)

## Attack paths

The second menu lists routes from outside to data. Choose one to light it up and fade the rest.

![An attack path](images/attack-path.png)

## Layers

**Layers** lifts the objects apart by kind: actors, security, network, compute, messaging and data.

![Layers view](images/layers.png)

## A window of its own

**Open in new window** moves the map into a floating window, for example on a second screen.

![The map in its own window](images/separate-window.png)

## What the map can't do yet

You can't add or remove objects or connections on it. Edit `review.json` for that; the map reloads
when you save.
