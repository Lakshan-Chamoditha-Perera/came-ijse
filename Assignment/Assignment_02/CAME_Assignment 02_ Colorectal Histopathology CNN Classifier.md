Assignment 02: Colorectal Histopathology CNN Classifier 

*CAME — Certified AI & ML Engineer \| Week 19/20 \| PyTorch \+ Google Colab GPU \| 100 Marks* 

| Mandatory Submission & Evaluation Rules — Read This First  1\. Submit ONE Python file on CMS: assignment02.py.  2\. Your entire implementation (CNN model, training loop, validation loop, inference, and metrics) MUST be written in PyTorch.  3\. Automatic 0-Mark Gate — Your submission will receive 0 marks for the entire assignment if ANY of the following is true:  • The file does not import torch or is not a valid Python (.py) script (e.g., submitting a .ipynb notebook). • build\_model(num\_classes) does not return a torch.nn.Module containing at least three nn.Conv2d layers.  • You use a pretrained model or transfer learning (ImageNet weights, torchvision.models with weights, VGG, ResNet, GoogLeNet, AlexNet, SqueezeNet, MobileNet, EfficientNet, etc.). You must design and train your CNN from scratch starting from random initialization.  • Predictions returned by predict() do not come from your PyTorch module's forward pass. • load\_trained\_model() fails to load your Google Colab trained weights into build\_model(9). 4\. Top-Level Import Rule: Importing assignment02.py must NOT start training and must NOT download data. Put your execution code inside main() under if \_\_name\_\_ \== "\_\_main\_\_":.  5\. Note: All tissue images are anonymised archival pathology patches used strictly for educational purposes. |
| :---- |

**1\. Standardized Execution Environment (Google Colab GPU)** 

| Required Development & Training Environment — Google Colab T4 GPU  Every student must develop and train their CNN under the exact same standardized environment: • Platform: Google Colab (https\://colab.research.google.com)  • Runtime Hardware Accelerator: GPU (Runtime \-\> Change runtime type \-\> T4 GPU) • Python & Libraries: Python 3.10+, PyTorch (torch), Torchvision (torchvision), Hugging Face Datasets (datasets), Pillow (PIL)  • Why Google Colab GPU? Training a multi-block CNN on thousands of colour histopathology patches takes \~2–4 minutes on a Colab T4 GPU, compared to over an hour on a laptop CPU.  • How CMS Evaluates Your Colab Training: You will train your CNN on Google Colab GPU, export your best trained checkpoint into TRAINED\_MODEL\_B64 inside assignment02.py using the provided helper snippet, and upload assignment02.py to CMS. CMS evaluates BOTH your PyTorch code and the accuracy of your Colab-trained model on unseen patient images. |
| :---- |

| \# Run this in the first cell of your Google Colab notebook:  \!pip install \-q torch torchvision datasets pillow  import torch  print('CUDA available:', torch.cuda.is\_available(), '\| Device:',  torch.cuda.get\_device\_name(0) if torch.cuda.is\_available() else 'CPU') |
| :---- |

*© 2026 Dasun Athukorala \| CAME Batch 02 \| Assignment 02 Page 1*  
**2\. Clinical Problem & Medical Dataset** 

In digital pathology, stained biopsy slides of colorectal tissue are scanned into high-resolution images and cut into small colour patches. Each patch belongs to one of 9 biological tissue classes. Unlike flat tabular data where XGBoost works well, histopathology classes are defined by 2D spatial patterns — gland rings, lymphocyte clusters, smooth-muscle fibres, mucus pools, and irregular tumour epithelium. A Convolutional Neural Network (CNN) learns these translation-invariant spatial features directly from raw RGB pixels. 

Dataset on Hugging Face Hub: 1aurent/NCT-CRC-HE (License: CC BY 4.0) 

URL: https\://huggingface.co/datasets/1aurent/NCT-CRC-HE 

Medical Source: National Center for Tumor Diseases (NCT Biobank, Heidelberg) & University Medical Center Mannheim (Zenodo DOI: 10.5281/zenodo.1214456). 

| Class Index  | Code  | Histological Tissue Type |
| :---- | :---- | :---- |
| 0  | ADI  | Adipose tissue (fat) |
| 1  | BACK  | Background (glass slide / empty region) |
| 2  | DEB  | Debris / necrosis |
| 3  | LYM  | Lymphocytes (immune cell  aggregates) |
| 4  | MUC  | Mucus |
| 5  | MUS  | Smooth muscle |
| 6  | NORM  | Normal colon mucosa |
| 7  | STR  | Cancer-associated stroma |
| 8  | TUM  | Colorectal adenocarcinoma  epithelium (tumour) |

**Standardized Colab Training Protocol** 

The full NCT\_CRC\_HE\_100K split is \~15 GB (100,000 patches). So that every student can load the data quickly and train in under 4 minutes on a free Google Colab GPU without running out of disk space, you must load only the NCT\_CRC\_HE\_100K split and create a deterministic balanced subset (or stream/slice at least 4,500 patches across all 9 classes, e.g., 500–1,000 patches per class) and split it 85% train / 15% validation using seed 42\. 

| Setting  | Standardized Value |
| :---- | ----- |
| Hugging Face Dataset ID  | 1aurent/NCT-CRC-HE (split: NCT\_CRC\_HE\_100K) |
| Number of Classes  | 9 (indices 0 to 8 in the exact order shown above) |
| Input Tensor Shape  Normalization  Loss Function  | (3, 64, 64\) — RGB image resized to 64 × 64  mean \= (0.5, 0.5, 0.5), std \= (0.5, 0.5, 0.5)  torch.nn.CrossEntropyLoss() |
| Optimizer  | torch.optim.AdamW(model.parameters(), lr=1e-3, weight\_decay=1e-4) |
| Default Batch Size  | 64 on Colab (or int(os.environ.get('CAME\_BATCH\_SIZE', 32))) |
| Default Epochs  | 12 on Colab (or int(os.environ.get('CAME\_EPOCHS', 12))) |

*© 2026 Dasun Athukorala \| CAME Batch 02 \| Assignment 02 Page 2*  
**3\. How CMS Evaluates Your Submission (Two-Stage Grading)** 

When you submit assignment02.py to CMS, the grading server runs two evaluations on CPU within \~25 seconds: 

| Evaluation Stage  | What CMS Does  | Marks |
| :---- | :---- | :---- |
| Stage A — Live PyTorch Code Audit  | CMS sets CAME\_DATA\_DIR to a small hidden folder of real histopathology patches on the server and runs your make\_transforms(), build\_datasets(),  make\_loaders(), build\_model(), train\_model(), predict(), and  classification\_report() for 2 epochs. This verifies that your data pipeline, CNN architecture, training loop, validation checkpointing, and metrics are genuinely implemented in PyTorch. | 65 Marks |
| Stage B — Colab Trained Model Evaluation (Unseen Patients) | CMS calls your load\_trained\_model() function (which reconstructs  build\_model(9) and loads the  weights you trained on Google Colab GPU from TRAINED\_MODEL\_B64) and runs predict() on a hidden external test set of unseen patients stored only on the CMS server. Marks are awarded based on your model's accuracy and macro recall on these unseen patients. | 35 Marks |

Why both stages matter: If you submit working code without training on Colab, Stage B fails (35 marks lost). If you paste someone else's weights without matching CNN code or a working training loop, Stage A and the architecture-matching gate fail. 

**4\. Required Functions & Specifications** 

Your assignment02.py file must define the following 9 functions and 1 string constant at module level: 

| TRAINED\_MODEL\_B64 \= """...""" \# Base64 string of your Colab-trained best\_model.pt  def official\_classes() \-\> list\[str\]:  def make\_transforms(train: bool):  def build\_datasets():  def make\_loaders(train\_dataset, val\_dataset, batch\_size: int):  def build\_model(num\_classes: int \= 9\) \-\> torch.nn.Module:  def train\_model(train\_loader, val\_loader, epochs: int, device: torch.device): def load\_trained\_model(device: torch.device) \-\> torch.nn.Module:  def predict(model: torch.nn.Module, loader, device: torch.device) \-\> torch.Tensor: def classification\_report(y\_true: torch.Tensor, y\_pred: torch.Tensor) \-\> dict: |
| :---- |

*© 2026 Dasun Athukorala \| CAME Batch 02 \| Assignment 02 Page 3*  
**Task 1 — Data Preprocessing & Loaders (15 Marks)** 

1\. official\_classes() must return the exact 9-element list: 

| \["ADI", "BACK", "DEB", "LYM", "MUC", "MUS", "NORM", "STR", "TUM"\] |
| :---- |

2\. make\_transforms(train: bool) must return a torchvision.transforms.Compose pipeline: 

• When train is True: Resize((64, 64)) \-\> RandomHorizontalFlip(p=0.5) \-\> RandomVerticalFlip(p=0.5) \-\> ToTensor() \-\> Normalize((0.5, 0.5, 0.5), (0.5, 0.5, 0.5)). (RandomVerticalFlip is optional, but RandomHorizontalFlip is required for training). 

• When train is False: Resize((64, 64)) \-\> ToTensor() \-\> Normalize((0.5, 0.5, 0.5), (0.5, 0.5, 0.5)). Never apply random flips to validation or test images. 

3\. build\_datasets() must check os.environ.get('CAME\_DATA\_DIR'): 

• If CAME\_DATA\_DIR is set (on CMS): load torchvision.datasets.ImageFolder(os.path.join(data\_dir, 'train'), transform=make\_transforms(True)) and ImageFolder(os.path.join(data\_dir, 'validation'), transform=make\_transforms(False)), and return (train\_dataset, val\_dataset). Do NOT import datasets or use the internet when CAME\_DATA\_DIR is set. 

• If CAME\_DATA\_DIR is not set (on Google Colab): load 1aurent/NCT-CRC-HE (split NCT\_CRC\_HE\_100K), wrap the train and validation subsets with make\_transforms(True) and make\_transforms(False) so each item returns (tensor\_3x64x64, int\_label\_0\_to\_8), and return (train\_dataset, val\_dataset). 

4\. make\_loaders(train\_dataset, val\_dataset, batch\_size) must return (train\_loader, val\_loader) using torch.utils.data.DataLoader with shuffle=True for train\_loader, shuffle=False for val\_loader, and num\_workers=int(os.environ.get('CAME\_WORKERS', 0)). 

**Task 2 — Custom CNN Architecture from Scratch (15 Marks)** 

build\_model(num\_classes=9) must construct and return a custom torch.nn.Module trained from random weights: 

• Allowed layer types only: Conv2d, BatchNorm2d, ReLU, MaxPool2d, AdaptiveAvgPool2d, Flatten, Dropout, Linear, Sequential. 

• Must follow the CNN Funnel Rule across at least 3 convolutional blocks (e.g., 3 \-\> 32 \-\> 64 \-\> 128 channels with 3×3 convolutions, padding=1, ReLU, and 2×2 MaxPool2d) followed by a classifier head ending in nn.Linear(..., num\_classes). 

• Forward pass on a batch of shape (N, 3, 64, 64\) must return raw logits of shape (N, num\_classes). Do NOT apply Softmax inside forward(), because nn.CrossEntropyLoss() applies log-softmax internally. 

• Parameter budget: total trainable parameters must be between 25,000 and 500,000. (Keeping your model compact ensures fast training and allows your weights to fit cleanly inside assignment02.py). 

*© 2026 Dasun Athukorala \| CAME Batch 02 \| Assignment 02 Page 4*  
**Task 3 — Training Loop, Validation & Best Checkpoint Restoration (25 Marks)** train\_model(train\_loader, val\_loader, epochs, device) must: 

1\. Call torch.manual\_seed(42), instantiate model \= build\_model(9).to(device), criterion \= nn.CrossEntropyLoss(), and optimizer \= torch.optim.AdamW(model.parameters(), lr=1e-3, weight\_decay=1e-4). 

2\. For each epoch (from 0 to epochs \- 1): 

• Training phase: set model.train(). Loop over train\_loader, move batches to device, call optimizer.zero\_grad(), forward pass, loss \= criterion(logits, labels), loss.backward(), and optimizer.step(). Track sample-weighted epoch train\_loss and train\_acc (fraction in 0.0..1.0). 

• Validation phase: set model.eval() and use with torch.no\_grad():. Loop over val\_loader and compute sample-weighted val\_loss and val\_acc (fraction in 0.0..1.0). 

• Checkpoint tracking: save a deep copy of the model's state\_dict whenever val\_acc is strictly greater than the best val\_acc seen so far (or if val\_acc ties within 1e-12 and val\_loss is lower). 

3\. After the loop finishes, load the best state\_dict back into model using model.load\_state\_dict(best\_state) and return (model, history), where history is a list of dicts: 

| history.append({  "train\_loss": float(train\_loss),  "train\_acc": float(train\_acc),  "val\_loss": float(val\_loss),  "val\_acc": float(val\_acc),  }) |
| :---- |

**Task 4 — Inference & Evaluation Metrics (10 Marks)** 

1\. predict(model, loader, device) must set model.eval(), iterate over loader inside with torch.no\_grad():, compute argmax(dim=1) on the logits, and return a 1-D torch.long tensor on CPU containing the predicted class index for every sample in loader order. 

2\. classification\_report(y\_true, y\_pred) takes two 1-D integer tensors and returns a dictionary with: • "accuracy": float — overall fraction of correct predictions (0.0 to 1.0). 

• "macro\_recall": float — mean of per-class recalls across all classes that have at least one true sample in y\_true. 

• "confusion": torch.Tensor of shape (9, 9\) and dtype torch.long, where entry \[i, j\] is the number of samples with true label i predicted as class j. 

**Task 5 — Embedding Your Colab-Trained Model & Unseen Patient Generalization (35 Marks)** 

Because CMS accepts a single Python file (assignment02.py), you will embed your trained model weights into the TRAINED\_MODEL\_B64 string inside assignment02.py using the helper functions below. On Google Colab, once train\_model() finishes, run encode\_model\_to\_b64(model) and paste the printed string into TRAINED\_MODEL\_B64. Your load\_trained\_model(device) function reconstructs build\_model(9).to(device), decodes TRAINED\_MODEL\_B64, loads the state\_dict, sets model.eval(), and returns the model. 

*© 2026 Dasun Athukorala \| CAME Batch 02 \| Assignment 02 Page 5*

| import base64, io, zlib  def encode\_model\_to\_b64(model: torch.nn.Module) \-\> str:  """Run this on Colab after training and paste the output into TRAINED\_MODEL\_B64.""" state \= {k: v.detach().cpu().half() for k, v in model.state\_dict().items()} buf \= io.BytesIO()  torch.save(state, buf)  compressed \= zlib.compress(buf.getvalue(), level=9)  return base64.b64encode(compressed).decode("ascii")  def load\_trained\_model(device: torch.device) \-\> torch.nn.Module:  """Rebuilds build\_model(9) and loads TRAINED\_MODEL\_B64 on CMS."""  model \= build\_model(9)  raw \= zlib.decompress(base64.b64decode(TRAINED\_MODEL\_B64.strip()))  state \= torch.load(io.BytesIO(raw), map\_location="cpu", weights\_only=True) state \= {k: v.float() if v.is\_floating\_point() else v for k, v in state.items()} model.load\_state\_dict(state)  model.to(device)  model.eval()  return model |
| :---- |

How the 35 Marks in Stage B Are Awarded on the Hidden Unseen Patient Test Set: 

| Unseen Patient Test Performance (Macro Recall)  | Marks Awarded (out of 35\) |
| :---- | :---- |
| load\_trained\_model(device) loads cleanly & macro\_recall \>= 0.40 | 10 / 35 |
| macro\_recall \>= 0.60 on hidden unseen patient test set  | 20 / 35 |
| macro\_recall \>= 0.72 on hidden unseen patient test set  | 30 / 35 |
| macro\_recall \>= 0.80 on hidden unseen patient test set  | 35 / 35 |

**5\. Complete Mark Breakdown (100 Marks Total)** 

| Component  | What CMS Verifies  | Marks |
| :---- | :---- | :---- |
| Gate  | PyTorch only, custom CNN (\>=3 Conv2d, no pretrained models), valid state\_dict | Pass / 0 |
| Task 1: Data Pipeline  | official\_classes, make\_transforms (train vs eval), build\_datasets,  make\_loaders | 15 |
| Task 2: CNN Architecture  | Allowed layers, raw logits (N, 9), parameter count in 25,000..500,000 | 15 |
| Task 3: Training & Checkpointing  | Weights update, loss decreases, best validation checkpoint restored | 25 |
| Task 4: Inference & Metrics  | Deterministic predict(), accurate accuracy, macro\_recall, (9, 9\)  confusion | 10 |

Task 5: Unseen Patient Test Colab-trained model evaluated on   
35 

hidden patient histopathology 

images 

*© 2026 Dasun Athukorala \| CAME Batch 02 \| Assignment 02 Page 6*  
**6\. Step-by-Step Student Workflow** 

Step 1: Open Google Colab (https\://colab.research.google.com) and select Runtime \-\> Change runtime type \-\> T4 GPU. 

Step 2: Write your solution functions (official\_classes, make\_transforms, build\_datasets, make\_loaders, build\_model, train\_model, predict, classification\_report, load\_trained\_model). 

Step 3: Train your CNN on the NCT\_CRC\_HE\_100K dataset on Colab GPU until your validation macro recall is above 0.80. 

Step 4: Run encode\_model\_to\_b64(model) on Colab, copy the base64 string, and paste it into TRAINED\_MODEL\_B64 \= """...""" inside assignment02.py. 

Step 5: Verify on Colab that load\_trained\_model(torch.device('cpu')) loads without error. 

Step 6: Keep the CMS ending below exactly as written. It does not run on Colab. On the server it grades your functions and the weights you trained. Then upload assignment02.py and press Play (▶) once. 

| def \_run\_on\_cms\_if\_needed() \-\> bool:  zpath \= Path("cms\_eval\_data.zip")  if not zpath.exists():  return False  import sys, runpy, zipfile  sys.modules\["a02\_cnn"\] \= sys.modules\["\_\_main\_\_"\]  with zipfile.ZipFile(zpath) as archive:  archive.extract("cms\_grader.py", ".")  runpy.run\_path("cms\_grader.py", run\_name="\_\_main\_\_")  return True  if \_\_name\_\_ \== "\_\_main\_\_":  if not \_run\_on\_cms\_if\_needed():  main() |
| :---- |

*© 2026 Dasun Athukorala \| CAME Batch 02 \| Assignment 02 Page 7*