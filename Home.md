# Image processing using ViT - for historical documents

**Goal:** This project solves a task of page images classification

**Scope:** Processing of images, training and evaluation of ViT model,
input file/directory processing, class (category) results of top
N predictions output, predictions summarizing into a tabular format, 
HF 😊 hub support for the model

## Model description

Fine-tuned model files can be found here:  [huggingface.co/k4tel/vit-historical-page](https://huggingface.co/k4tel/vit-historical-page) 🔗

- **Developed by:** Kate L
- **Funded by ATRIUM:** 
- **Shared by ATRIUM & UFAL:**
- **Model type:** finetuned ViT
- **Base model repository:** [google/vit](https://huggingface.co/google/vit-base-patch16-224) 🔗

#### Training Hyperparameters
        
* eval_strategy "epoch"
* save_strategy "epoch"
* learning_rate 5e-5
* per_device_train_batch_size 8
* per_device_eval_batch_size 8
* num_train_epochs 3
* warmup_ratio 0.1
* logging_steps 10
* load_best_model_at_end True
* metric_for_best_model "accuracy"      

### Data

Training set of the model: **8950** images 

#### Categories

- **DRAW 📈**:	1182	(11.89%)  - drawings, maps, paintings with text

- **DRAW_L 📈📏**:	813	(8.17%)   - drawings, maps, paintings with a table legend or inside tabular layout / forms

- **LINE_HW ✏️📏**:	596	(5.99%)   - handwritten text lines inside tabular layout / forms

- **LINE_P 📏**:	603	(6.06%)   - printed text lines inside tabular layout / forms

- **LINE_T 📏**:	1332	(13.39%)  - machine typed text lines inside tabular layout / forms

- **PHOTO 🌄**:	1015	(10.21%)  - photos with text

- **PHOTO_L 🌄📏**:	782	(7.86%)   - photos inside tabular layout / forms

- **TEXT 📰**:	853	(8.58%)   - mixed types, printed, and handwritten texts 

- **TEXT_HW ✏️📄**:	732	(7.36%)   - only handwritten text

- **TEXT_P 📄**:	691	(6.95%)   - only printed text

- **TEXT_T 📄**:	1346	(13.53%)  - only machine typed text

#### Data preprocessing 

During training the following transforms were applied randomly with a 50% chance:

* transforms.ColorJitter(brightness 0.5)
* transforms.ColorJitter(contrast 0.5)
* transforms.ColorJitter(saturation 0.5)
* transforms.ColorJitter(hue 0.5)
* transforms.Lambda(lambda img: ImageEnhance.Sharpness(img).enhance(random.uniform(0.5, 1.5)))
* transforms.Lambda(lambda img: img.filter(ImageFilter.GaussianBlur(radius=random.uniform(0, 2))))

Evaluation set (10% of the above stats): **995** images 

### Results 📊

Evaluation set's accuracy (Top-3):  **99.6%** 

⚠️ Regarding the model output, **Top-3** is enough to cover most of the images, 
setting **Top-5** will help with a small number of difficult to classify samples.
Finally, using **Top-11** option will give you a **raw version** of class scores returned by the model

#### Contacts

For support write to 📧 lutsai.k@gmail.com 📧
