# Handle Difficult Barcodes {#handle-difficult-barcodes}

This guide provides techniques for improving barcode detection in challenging conditions.

## Common Challenges {#common-challenges}

- Poor lighting or shadows
- Blurry or out-of-focus images
- Small or distant barcodes
- Damaged or partially obscured barcodes
- Low contrast between bars and background

## Improving Detection {#improving-detection}

### Adjust Patch Size {#adjust-patch-size}

For small or distant barcodes, use a smaller patch size:

```javascript
locator: {
  patchSize: "small"  // or "x-small" for very small barcodes
}
```

### Increase Resolution {#increase-resolution}

Higher resolution provides more detail:

```javascript
inputStream: {
  size: 1280,  // Larger processing size
  constraints: {
    width: { ideal: 1920 },
    height: { ideal: 1080 }
  }
}
```

### Disable Half Sampling {#disable-half-sampling}

For fine details, process at full resolution:

```javascript
locator: {
  halfSample: false
}
```

### Try another scan-line processor {#try-another-scan-line-processor}

If boxes cover the barcode but the text is wrong or missing, try a different
[scan-line processor](../reference/configuration.md#decoder-scanline-processors).
By default, midpoint runs only after a miss. To start with midpoint when
adaptive returns an incorrect value, replace the list with `["midpoint"]`.

```javascript
decoder: {
  readers: ["ean_reader"],
  scanlineProcessors: ["midpoint"]
}
```

If no boxes cover the barcode, adjust resolution and locator settings first.

### Try a longer scan line

If a box cuts off the ends of a barcode, the default
[`decoder.scanlineExtensions`](../reference/configuration.md#decoder-scanline-extensions)
setting tries 10% beyond each end of the box, then 35% and 40% if needed.
Check that longer lines do not pick up nearby barcodes.

## Handling False Positives {#handling-false-positives}

### Validate Results {#validate-results}

Check the format and any constraints your application knows about. EAN and
UPC readers already check the check digit. Several misread digits can still
produce a valid checksum, so a product lookup can add useful evidence.

```javascript
Quagga.onDetected(function(result) {
  // Check if result has expected format
  if (result.codeResult.format !== 'ean_13') {
    return;  // Ignore unexpected formats
  }
  
  // Example application check against your own product catalog
  if (!knownProductCodes.has(result.codeResult.code)) {
    return;
  }
  
  processBarcode(result.codeResult.code);
});
```

### Require Multiple Reads {#require-multiple-reads}

Confirm detection across multiple frames:

```javascript
let lastCode = null;
let readCount = 0;

Quagga.onDetected(function(result) {
  const code = result.codeResult.code;
  
  if (code === lastCode) {
    readCount++;
    if (readCount >= 3) {
      // Confirmed detection
      processBarcode(code);
      readCount = 0;
    }
  } else {
    lastCode = code;
    readCount = 1;
  }
});
```

## Using Debug Flags {#using-debug-flags}

Enable visual debugging to understand detection issues:

```javascript
Quagga.init({
  debug: true,
  decoder: {
    debug: {
      drawBoundingBox: true,
      drawScanline: true
    }
  },
  locator: {
    debug: {
      showFoundPatches: true
    }
  }
});
```

See [Use Debug Flags](use-debug-flags.md) for complete details.

## Related {#related}

- [Configuration Reference](../reference/configuration.md) - All configuration options
- [Optimize Performance](optimize-performance.md) - Balance accuracy vs speed
- [Use Debug Flags](use-debug-flags.md) - Diagnostic tools

---

[← Back to How-To Guides](index.md)
