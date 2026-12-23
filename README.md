# Finding white and yellow lane markings in road photos

We used OpenCV to highlight lane markings in red. A bright object beside the road can look like a white stripe, so the first step is to draw a boundary around the part of the road you want to inspect.

[See the detection examples](Lane_Detection_Results.pdf.pdf) · [Open the Python script](Lane_Detection_Source_Code.py.py)

## Try it on a road photo

Use Python 3 on a desktop with Tkinter and an interactive Matplotlib window. From the folder containing the script, run the following commands.

```bash
python -m pip install opencv-python numpy matplotlib
python Lane_Detection_Source_Code.py.py
```

1. Click **Upload Image** and choose a road photo.
2. Click **Run Detection**. In the plot window, click at least three points around the road and press **Enter**.
3. Check the red overlay. If painted lines disappear in shadow, adjust the brightness threshold and run the detector again.

## Reading the overlay

The script converts the image to HSV, builds separate masks for white and yellow pixels and keeps the pixels inside the selected area. The red marks show which pixels passed those checks. Gaps in a dashed line remain gaps.

Try the same photograph twice, first with a tight boundary around the road and then with the road shoulder included. This makes it easier to see which bright objects the colour thresholds also pick up. The method works best on clear daytime images and does not estimate a continuous lane boundary.

## Course materials

[Report](Lane_Detection_Project_Report.pdf.pdf) · [Slides](Lane_Detection_Presentation.pdf.pdf) · [Flowchart](Lane_Detection_Flowchart.pdf.pdf)

## Project Team


- Muhammad Usman Shah
- Muhammad Wajid Jamal

**Submitted to:** Ms. Zulaikha Kiran and Ms. Aliza  
**Course:** EE 449L – Digital Image Processing  
**University:** Namal University, Mianwali
