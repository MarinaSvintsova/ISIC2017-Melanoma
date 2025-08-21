# ISIC2017-Melanoma
This student project implements a CNN classifier to detect melanoma in skin lesion images (ISIC 2017).
*Binary CNN models for skin lesion verification*  

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue)](https://www.python.org/)
[![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange)](https://www.tensorflow.org/)

## 📌 Project Overview  
Учебный проект по бинарной классификации меланомы на датасете ISIC 2017. Сравнение двух подходов:  
- Кастомная CNN  
- Transfer Learning (ResNet50, EfficientNet-B3)  

**Пример предсказания:**  
![Prediction Example](images/demo.png) *(добавьте реальный скриншот)*  

## 🛠️ Technical Details  
### Модели  
| Модель          | Accuracy | Precision | Recall | F1-score |  
|-----------------|----------|-----------|--------|----------|  
| Custom CNN      | 0.87     | 0.85      | 0.82   | 0.83     |  
| ResNet50        | 0.91     | 0.89      | 0.88   | 0.88     |  

### Технологии  
- **Язык:** Python 3.8+  
- **Фреймворки:** TensorFlow/Keras  
- **Анализ:** Pandas, Matplotlib  
- **Разработка:** Jupyter Notebook  

## 🚀 Installation  
```bash
git clone https://github.com/your-username/melanoma-classification.git
cd melanoma-classification
pip install -r requirements.txt
