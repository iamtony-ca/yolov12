
# activate venv
source ./venv/bin/activate

# onnx converter
yolo export model=yolo12n.pt format=onnx simplify=True dynamic=False imgsz=608