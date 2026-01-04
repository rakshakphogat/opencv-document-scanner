# Document Scanner

A Python-based document scanner that automatically detects document edges, performs perspective transformation, and saves the scanned output.

## Features

- **Image Loading & Preprocessing**: Loads and resizes document images for processing
- **Edge Detection**: Uses Canny edge detection to identify document boundaries
- **Contour Detection**: Finds and sorts contours to locate the document's four corners
- **Perspective Transformation**: Warps the document to a flat, rectangular view
- **Auto-Save**: Automatically saves the scanned document as `scanned.jpg`

## Requirements

```bash
pip install numpy matplotlib opencv-python
```

## Usage

1. **Set Image Path**: Update the `im_path` variable in the second cell with the path to your document image:

   ```python
   im_path = 'path/to/your/document.jpg'
   ```

2. **Run All Cells**: Execute all cells in the notebook sequentially

3. **Output**: The scanned document will be:
   - Displayed in the notebook
   - **Automatically saved as `scanned.jpg`** in the current directory

## How It Works

1. **Load & Resize**: Original image is loaded and resized to 1500x880 pixels
2. **Grayscale Conversion**: Image converted to grayscale for edge detection
3. **Gaussian Blur**: Applied to reduce noise (5x5 kernel)
4. **Canny Edge Detection**: Detects edges with thresholds (75, 200)
5. **Contour Detection**: Finds all contours and selects the largest 4-sided polygon
6. **Corner Reordering**: Arranges corners in correct order (top-left, top-right, bottom-right, bottom-left)
7. **Perspective Transform**: Warps document to 800x800 flat view using `cv2.getPerspectiveTransform()`
8. **Save Output**: Uses `cv2.imwrite()` to save the scanned document as `scanned.jpg`

## Output

- **File Name**: `scanned.jpg`
- **Resolution**: 800x800 pixels
- **Format**: JPEG
- **Location**: Same directory as the notebook

## Notes

- Ensure your document has clear edges against a contrasting background
- The algorithm works best with rectangular documents (papers, receipts, cards, etc.)
- Adjust Canny edge detection thresholds if edges aren't detected properly

## Troubleshooting

- **"Image file not found"**: Verify the `im_path` is correct and the file exists
- **No 4-sided contour found**: Ensure document has clear, visible edges
- **Poor scan quality**: Try adjusting the Gaussian blur kernel or Canny thresholds

## License

Free to use for educational and personal projects.
