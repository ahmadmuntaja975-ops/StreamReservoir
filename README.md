# StreamReservoir

Sample a fixed number of records without replacement from an iterator.

## Usage

Python 3.11+ · Standard library only · Runs offline

```sh
python main.py
python main.py --test
python main.py --example > input.json
python main.py input.json
```

Use an integer seed for reproducibility. The sampling routine holds at most k records, while the CLI loads the JSON input in memory.

## Example input

```json
{
  "records": [
    1,
    2,
    3,
    4,
    5,
    6,
    7,
    8
  ],
  "k": 3,
  "seed": 5
}
```

## Example result

```json
{
  "sample": [
    8,
    2,
    5
  ],
  "seen": 8
}
```

## Reference check

The built-in test evaluates `len(set(output["sample"])) == 3 and output["seen"] == 8` on the example result. Edit the input file to try your own data. Intended for small, well-formed inputs.

[Source and tests](main.py) · Developed with AI assistance.

## Offline report

[View the sample input and output](https://ahmadmuntaja975-ops.github.io/My-Portofolio/#work-StreamReservoir)

Run `python main.py --report report.html` for the built-in example or `python main.py input.json --report custom.html` for your data. Open the new file in a browser. Existing files are protected from overwrites.

**Sample coverage**. Bar length represents absolute magnitude. Negative values use orange. Expand the results panel to inspect the JSON. The report contains your results, so review it before sharing.
