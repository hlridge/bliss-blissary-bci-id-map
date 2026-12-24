# bliss-blissary-bci-id-map

## Description
A JSON mapping of Blissary IDs and BCI-AV IDs for Bliss language.

## License
This data is licensed under the Creative Commons Attribution 4.0 International (CC BY 4.0) license. For more details, see the [LICENSE](LICENSE) file in this repository or visit [Creative Commons BY 4.0](https://creativecommons.org/licenses/by/4.0/).

## Attribution
Credit it as: `Blissary.com (https://blissary.com/licence), CC BY 4.0`

### Blissary
- **Author**: Hannes Ljusås
- **Source**: [Blissary](https://blissary.com)

### BCI-AV
- **Author**: Blissymbolics Communication International
- **Source**: [BCI-AV 2026](https://www.blissymbolics.org/index.php/bci-av-2026)

## Usage
To use this data, you can import the JSON file into your project.

### ES Modules
```javascript
import mapping from './blissary_to_bci_mapping.json';
```

### CommonJS

```javascript
const mapping = require('./blissary_to_bci_mapping.json');
```

### Dynamically

```javascript
fetch('https://raw.githubusercontent.com/hlridge/Bliss-Blissary-BCI-ID-Map/main/blissary_to_bci_mapping.json')
  .then(response => response.json())
  .then(data => {
    // Do something with your data here
  });
```

## Versions
The file on `main` is the newest. Each version is also tagged and can be read at its own address, with the tag in place of `main`:

```
https://raw.githubusercontent.com/hlridge/Bliss-Blissary-BCI-ID-Map/v2.0.0/blissary_to_bci_mapping.json
```

The versions differ in how `blissSvgBuilderCode` writes letters, so choose by the [bliss-svg-builder](https://www.npmjs.com/package/bliss-svg-builder) version you draw with:

| Mapping | Letters, as in "Germany" | Letters are drawn by bliss-svg-builder |
|---|---|---|
| v2.0.0 and later | `B243/!DEU!` | 1.2.0 or later |
| v1.3.0 | `B243/XD/XE/XU` | 1.0.0, 1.1.0 and 1.2.0 |

From v2.0.0, letters are written as text between exclamation marks. bliss-svg-builder 1.1.0 and older leave those letters out of the drawing. v1.3.0 is the last version with the older spelling. The IDs are the same in both.

## Advanced Usage: Git Submodule (Optional)
For those who are comfortable with Git, this repository can be included as a submodule in your project. This allows you to keep the mapping easily up-to-date. To add this repository as a submodule, run:

```bash
git submodule add https://github.com/hlridge/Bliss-Blissary-BCI-ID-Map.git folder-name
git submodule update --init --recursive
```

To update the submodule to the latest version:

```bash
git submodule update --remote folder-name
```
