# 3D Objects Counter+ | Count connected objects

[Use the Fiji interface](FIJI.md) | [Arguments](#arguments) | [Result object](#result-object) | [Worked example](#worked-example) | [Export CSV](#export-csv)

## Quick example

[Install the plugin](FIJI.md#install). [Download Practice.groovy](https://raw.githubusercontent.com/Jay2owe/3DObjectsCounterPlus/main/demo/Practice.groovy) with **Save link as**. Open the file in the Fiji Script Editor, select **Language > Groovy** and click **Run**. The script creates its own input and prints the row count and first row. It requires no plots.

The script defines `analyze(image)`. To change settings, edit its opening lines. This is the complete wrapper around the plugin call.

```groovy
def analyze(image) {
    def options = sc.fiji.oc3dplus.api.OC3DPlus.builder()
        .threshold(40).minSize(1).excludeOnEdges(false).build()
    def result = sc.fiji.oc3dplus.api.OC3DPlus.count(image, options)
    def table = result.statistics()
    return [result: result, table: table]
}
```

## Arguments

These are the settings used in this example. Optional alternatives are marked separately.

| Input or setting | Meaning |
| --- | --- |
| `image` | Intensity stack. The practice image is uncalibrated. |
| `threshold(40)` | Background is zero. The four blocks have values 50, 100, 150 and 200. |
| `minSize(1)` | Keep even a single voxel. Raise this to suppress isolated noise. |
| `excludeOnEdges(false)` | Keep objects touching an image boundary. |

## Result object

`run.table` is an ImageJ ResultsTable ready for export. It has **4 rows** in this run. `run.result` holds the plugin output, including details outside the table. The following names apply to `r = run.result` unless stated otherwise. Optional outputs may be empty or unavailable.

| Member | Meaning |
| --- | --- |
| `statistics()` | One row per retained object. The first volume is 8 x 8 x 3 voxels. |
| `objectCount()` | Number of accepted objects. |
| `foundObjects()` | Detected objects available for further measurements. |
| `labelImage()` | Label image for checking object boundaries when generated. |
| `filterLabels(), survivingPerFilter()` | Match filter names to the numbers left after each step. |

## Accessing results

Insert these lines immediately after `def run = analyze(image)` in [the script](../demo/Practice.groovy). Row indices start at zero. Use the exact column heading, including spaces and units.

```groovy
def r = run.result
println r.objectCount()
println r.statistics().getRowAsString(0)
println run.table.getHeadings()
if (run.table.size()) {
    println run.table.getValue("Volume (pixel^3)", 0)
}
```

## Worked example

Expect four objects with 192 voxels each. Raising the threshold to 125 keeps only the two brightest blocks.

Selected columns from the practice CSV. For longer tables the first two rows and last row are shown.

| Volume (pixel^3) | Nb of obj. voxels | IntDen | Mean |
| --- | --- | --- | --- |
| 192 | 192 | 9600 | 50 |
| 192 | 192 | 19200 | 100 |
| 192 | 192 | 38400 | 200 |

To inspect all rows, uncomment `table.show("Measurements")` in the script.

## Export CSV

Insert this after the analysis call. The temporary filename prevents overwriting earlier results. The printed path identifies the saved file.

```groovy
def csv = File.createTempFile("measurements-", ".csv", new File(System.getProperty("user.home")))
run.table.saveAs(csv.path)
println csv.path
```

## Use your own data

Save the downloaded script in your home folder. In a **new** Groovy script, load its method without running the practice input. Select the input image first.

```groovy
def script = new GroovyShell(this.class.classLoader).parse(new File(System.getProperty("user.home"), "Practice.groovy"))
def image = ij.IJ.getImage()
def run = script.analyze(image)
def r = run.result
println run.table.size()
```

## Troubleshooting

If touching regions merge, inspect the mask at the chosen threshold before changing the minimum size.
