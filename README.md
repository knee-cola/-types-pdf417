# @types/pdf417

This package contains type definitions for pdf417 (https://github.com/NCR-Shi/pdf417).

## Details

Files were exported from https://github.com/DefinitelyTyped/DefinitelyTyped/tree/master/types/pdf417.

### Additional Details

- Last updated: [Current Date]
- Dependencies: none
- Global values: none

## Credits

These definitions were written by the TypeScript community.

## Usage

Install with:

```bash
npm install --save-dev @types/pdf417
```

or

```bash
yarn add --dev @types/pdf417
```

## Type Definition

The library exports a single default function:

```typescript
declare function generateBarcode(
    text: string,
    blockWidth: number,
    blockHeight: number
): string;

export default generateBarcode;
```

### Parameters

- **text**: string - The text to encode into the barcode
- **blockWidth**: number - Width of the basic unit used for drawing the barcode in pixels
- **blockHeight**: number - Height of the basic unit used for drawing the barcode in pixels

### Returns

Returns a base64 encoded image data URL that can be used as an img src.

### Example

```typescript
import generateBarcode from 'pdf417';

const barcodeUrl = generateBarcode('Hello World', 2, 2);
// Use in React: <img src={barcodeUrl} />
```

## License

MIT
