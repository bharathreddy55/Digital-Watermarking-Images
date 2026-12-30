# Digital Image Watermarking

How much of a hidden QR code survives a change to an image? This Colab notebook compares least significant bit (LSB) embedding, discrete cosine transform (DCT) embedding and a sequential approach.

[**View the notebook and saved comparisons**](Digital_Watermarking_Systems.ipynb) · [Open in Colab](https://colab.research.google.com/github/bharathreddy55/Digital-Watermarking-Images/blob/main/Digital_Watermarking_Systems.ipynb)

## Reproduce the comparison

1. Open a copy in Google Colab. Run the installation cell for the Python dependencies and the ZBar library.
2. Upload a test image you own. Use a non-sensitive example string for the QR payload.
3. Run the QR generation and embedding cells in order. Keep the original image for DCT extraction.
4. Compare the original, watermarked and recovered images in the plots. Record the input dimensions and payload size with each result.
5. Review the compression and noise experiments, then run the sequential comparison. Start a fresh runtime before reproducing a result on a different image.

## How the experiment works

```mermaid
flowchart TD
  A["Cover image and QR code"] --> B["LSB"]
  A --> C["DCT"]
  A --> D["Sequential embedding"]
  B --> E["Recover QR image"]
  C --> E
  D --> E
  E --> F["Compare quality and recovered content"]
```

| Measure | Question |
| --- | --- |
| PSNR and SSIM | How much did the cover image change? |
| Bit agreement | How much of the original QR pattern was recovered? |
| QR decoding | Does the recovered code yield the expected text? |
| Embedding and extraction time | How long did each step take in this runtime? |

## Limits and next tests

A visually similar image can still contain an unreadable QR code. Compare decoding and bit agreement separately. Results depend on the cover image, payload size and transformation settings. A broader comparison needs several images and repeated runs with the same settings.

[Notebook validation](https://github.com/bharathreddy55/Digital-Watermarking-Images/actions/workflows/notebook.yml) checks the notebook structure and parses Python cells without executing Colab commands or external services.
