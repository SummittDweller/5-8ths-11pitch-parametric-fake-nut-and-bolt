# 5/8-11 UNC Hex Nut + Hollow Threaded Rod — FreeCAD Macro

Generates a parametric **5/8-11 UNC finished hex nut** and a **1-inch hollow threaded rod**
using the Fasteners Workbench geometry engine, bypassing the broken GUI command layer in
FreeCAD 1.1.

---

## Requirements

- **FreeCAD 1.1** (tested on build 20260325)
- **Fasteners Workbench** installed via Tools → Addon Manager

---

## Files

| File | Purpose |
|---|---|
| `5_8_11_UNC.FCMacro` | The macro — copy contents below |
| `README.md` | This file |
| `Five8ths-11-UNC-fake-nut-and-rod.stl` | For 3D printing.  Print it WITHOUT supports! |  

---

## Macro Code

Save the following as `5_8_11_UNC.FCMacro` in your FreeCAD macros folder
(`~/Library/Application Support/FreeCAD/v1-1/Macro/` on macOS).

```python
# 5_8_11_UNC.FCMacro
# Parametric 5/8-11 UNC Hex Nut + Hollow Threaded Rod
# ── USER PARAMETERS — edit these to change the output ────────────────────────
NUT_THICKNESS_IN = 35/64   # Nut height in inches. Standard finished hex = 35/64"
                            # Coupling nut (original shape) = 2.125"
ROD_LENGTH_IN    = 1.0     # Threaded rod length in inches (use decimals, e.g. 1.5)
ROD_HOLLOW       = True    # True = hollow bore through center (minor dia 0.527")
THREAD_ON_NUT    = True    # True = threaded bore geometry on nut
THREAD_ON_ROD    = True    # True = threaded OD geometry on rod
# ─────────────────────────────────────────────────────────────────────────────

import FreeCAD, FreeCADGui, Part, screw_maker
from FastenerBase import FsData
from FreeCAD import Base

FreeCADGui.activateWorkbench("FastenersWorkbench")

doc = FreeCAD.ActiveDocument
if doc is None:
    doc = FreeCAD.newDocument("UNC_5_8_11")

s = screw_maker.Screw()

class FA:
    pass

# ── NUT ──────────────────────────────────────────────────────────────────────
fa = FA()
fa.Type = fa.baseType = 'ASMEB18.2.2.13'
fa.Diameter = fa.calc_diam = '5/8in'
fa.calc_len   = None
fa.LeftHanded = False
fa.Thread     = THREAD_ON_NUT
fa.dimTable   = FsData['ASMEB18.2.2.13def']['5/8in']

nut_full = s.createScrew('makeHexNut', fa)

# Trim coupling nut down to correct hex nut thickness
nut_thick_mm = NUT_THICKNESS_IN * 25.4
bb = nut_full.BoundBox
trim_box = Part.makeBox(
    bb.XLength + 2, bb.YLength + 2, bb.ZLength,
    Base.Vector(bb.XMin - 1, bb.YMin - 1, nut_thick_mm)
)
nut_shape = nut_full.cut(trim_box)

n = doc.addObject("Part::Feature", "Nut_5_8_11_UNC")
n.Shape = nut_shape
n.ViewObject.ShapeColor = (0.75, 0.75, 0.80)
FreeCAD.Console.PrintMessage(
    f"NUT: {NUT_THICKNESS_IN:.5f}in ({nut_thick_mm:.3f}mm) thick\n"
)

# ── THREADED ROD ─────────────────────────────────────────────────────────────
fr = FA()
fr.Type = fr.baseType = 'ThreadedRodInch'
fr.Diameter = fr.calc_diam = '5/8in'
fr.calc_len   = f'{int(ROD_LENGTH_IN)}in' if ROD_LENGTH_IN == int(ROD_LENGTH_IN) \
                else str(ROD_LENGTH_IN * 25.4)
fr.LeftHanded = False
fr.Thread     = THREAD_ON_ROD
fr.dimTable   = FsData['ThreadedRodInchdef']['5/8in']

try:
    rod_shape = s.createScrew('makeThreadedRod', fr)
except Exception as e:
    FreeCAD.Console.PrintWarning(f"Threaded rod failed ({e}), falling back to unthreaded\n")
    fr.Thread = False
    rod_shape = s.createScrew('makeThreadedRod', fr)

if ROD_HOLLOW:
    minor_r = 0.527 * 25.4 / 2
    rod_len_mm = ROD_LENGTH_IN * 25.4
    bore = Part.makeCylinder(minor_r, rod_len_mm + 2, Base.Vector(0, 0, -1))
    rod_shape = rod_shape.cut(bore)

r = doc.addObject("Part::Feature", "Rod_5_8_11_UNC")
r.Shape = rod_shape
r.Placement.Base = Base.Vector(50, 0, 0)
r.ViewObject.ShapeColor = (0.85, 0.70, 0.30)
FreeCAD.Console.PrintMessage(
    f"ROD: {ROD_LENGTH_IN}in ({ROD_LENGTH_IN*25.4:.3f}mm) long"
    f"{', hollow' if ROD_HOLLOW else ''}\n"
)

doc.recompute()
FreeCADGui.activeDocument().activeView().viewIsometric()
FreeCADGui.SendMsgToActiveView("ViewFit")
FreeCAD.Console.PrintMessage("COMPLETE\n")
```

---

## Parameters Reference

| Parameter | Default | Description |
|---|---|---|
| `NUT_THICKNESS_IN` | `35/64` | Nut height in inches. `35/64` ≈ 0.547" = ASME B18.2.2 standard finished hex nut |
| `ROD_LENGTH_IN` | `1.0` | Rod length in inches. Use any decimal, e.g. `1.5`, `2.0`, `0.75` |
| `ROD_HOLLOW` | `True` | Bores the rod center at the 5/8-11 minor diameter (0.527" / 13.39 mm) |
| `THREAD_ON_NUT` | `True` | Adds threaded geometry to the nut bore |
| `THREAD_ON_ROD` | `True` | Adds threaded geometry to the rod OD |

### Key 5/8-11 UNC Dimensions (ASME B18.2.2 / ANSI B1.1)

| Dimension | Inches | mm |
|---|---|---|
| Major diameter | 0.6250" | 15.875 mm |
| Minor diameter (internal) | 0.5270" | 13.386 mm |
| Thread pitch | 1/11" | 2.309 mm |
| Hex nut across flats | 15/16" | 23.812 mm |
| Hex nut thickness (finished) | 35/64" | 13.891 mm |

---

## Saving the Macro

1. In FreeCAD go to **Macro → Macros…**
2. Click **Create**, name it `5_8_11_UNC.FCMacro`, click **OK**
3. Select all content in the editor (**Cmd+A**), delete it
4. Paste the macro code above
5. Press **Cmd+S** to save
6. Close the editor

---

## Running the Macro

1. Go to **File → New** to open a blank document first
2. Go to **Macro → Macros…**
3. Select `5_8_11_UNC.FCMacro`
4. Click **Execute**
5. Check the **Report View** panel (View → Panels → Report View) for confirmation.

---

## Exporting to STL for 3D Printing

### Method 1 — GUI export (one object at a time)

1. In the **Model tab** on the left, click `Nut_5_8_11_UNC` to select it
2. Go to **File → Export…**
3. In the file type dropdown select **STL Mesh (*.stl)**
4. Name the file `nut_5_8_11_UNC.stl` and click **Save**
5. In the mesh export dialog that appears:
   - Set **Maximum deviation** to `0.05 mm` — this gives fine enough resolution
     to capture thread geometry
   - Leave angular deviation at the default
   - Click **OK**
6. Repeat steps 1–5 for `Rod_5_8_11_UNC`, saving as `rod_5_8_11_UNC_1in.stl`

### Method 2 — Python Console batch export

Exports both objects at once. Paste into **View → Panels → Python Console**,
changing `export_path` to your target folder first:

```python
import Mesh, MeshPart, FreeCAD

doc = FreeCAD.ActiveDocument
export_path = "/Users/mark/Desktop/"   # ← change this to your folder

for obj_name, filename in [
    ("Nut_5_8_11_UNC",  "nut_5_8_11_UNC.stl"),
    ("Rod_5_8_11_UNC",  "rod_5_8_11_UNC_1in.stl"),
]:
    obj = doc.getObject(obj_name)
    mesh = MeshPart.meshFromShape(
        Shape=obj.Shape,
        LinearDeflection=0.05,    # mm — lower = finer mesh, larger file
        AngularDeflection=0.1,    # radians
        Relative=False
    )
    mesh.write(export_path + filename)
    FreeCAD.Console.PrintMessage(f"Exported: {export_path}{filename}\n")
```

The Report View will confirm each file as it is written.

### STL quality settings

| Setting | Value | Notes |
|---|---|---|
| `LinearDeflection` | `0.05 mm` | Controls facet size — fine enough for threads |
| `AngularDeflection` | `0.1 rad` | Controls curve smoothness |
| Alternate fine setting | `0.01 mm` | Use for very small features; larger 
