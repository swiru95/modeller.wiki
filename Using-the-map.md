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

A range such as **Low–Critical** means the facts that would settle it are missing.

## Move around

| To | Do |
|---|---|
| Move an object | Drag it |
| Move a whole zone | Drag its title |
| Fold or unfold a zone | Double-click its title; it becomes one tile with its worst risk |
| Centre on an object | Double-click it, or type its name in **Find** and press Enter |
| Rotate | Drag empty space, or use the arrow keys after clicking the map |
| Pan | Shift-drag, Alt-drag, or switch **Pan** on |
| Zoom | Scroll (towards the pointer), or **+** and **−** |
| Straighten the view | **Top** or **3D** |
| Undo a move | **Undo**, or Cmd/Ctrl+Z |
| Restore the layout | **Reset layout**, then click again to confirm |
| Use the keyboard | **[** and **]** pick an object, **Enter** opens it, **Esc** closes |

**?** shows this legend on the map. Positions are saved in `layout.json` next to the review.

## Details of one object

Click an object or a zone title. The panel lists its properties, the connections into it, the data it
holds and its threats. Click a property to answer it right there. Click a threat to see why it has
that score, what would close it, and to dismiss it.

![Answering in the panel](images/answer-in-panel.png)

## Colour by

The first menu chooses what colour means: **risk**, **data class**, **missing facts** or a **plain
hologram**.

![Coloured by missing facts](images/missing-facts.png)

## Attack paths

The second menu lists routes from outside to data. Choose one to light it up and fade the rest.

![An attack path](images/attack-path.png)

## Folding

![A folded cluster](images/folded-zone.png)

## Layers

**Layers** lifts the objects apart by kind: actors, security, network, compute, messaging and data.

![Layers view](images/layers.png)

## A window of its own

**Open in new window** moves the map into a floating window, for example on a second screen.

![The map in its own window](images/separate-window.png)

## What the map can't do yet

You can't add or remove objects or connections on it. Edit `review.json` for that; the map reloads
when you save.
