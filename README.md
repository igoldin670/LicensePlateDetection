# License plate detection

This reads license plates from a video and draws each plate number above its car.

1. `main.py` finds vehicles with YOLOv8, tracks them between frames with SORT, finds plates with a second YOLO model, and reads the text with EasyOCR. It writes at most one reading per car per frame to a CSV.
2. `add_missing_data.py` estimates the boxes for missed frames between two readings of the same car.
3. `visualize.py` draws the boxes and plate numbers and saves `out.mp4`.

It only accepts seven-character plates in the pattern two letters, two digits, three letters. Characters that OCR often confuses, such as `O` and `0`, are swapped to fit that pattern, so some text in another format still gets through. For example, `0034561` is read as `OO34SGI`. Text that can't be made to fit is skipped.

## Run it

```bash
pip install -r requirements.txt
git clone https://github.com/abewley/sort.git
```

The scripts import `sort/sort.py`, which isn't included here. They also use fixed Windows paths under `C:\Code\License Detection`, so change those to your own video, model, and CSV locations first. Both model files are in this repository.

```bash
python main.py
python add_missing_data.py
python visualize.py
```
