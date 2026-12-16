# AI-Powered-Deepfake-Image-Recognition-Web-Application
The project was developed using Python, PyTorch, OpenCV, Streamlit, and Hugging Face Transformers. The system processes uploaded images using image preprocessing, face detection, metadata analysis, and a Vision Transformer (ViT) AI model to classify images as real or fake. A Streamlit web interface was created for uploading images and viewing 
 Python Program Used:
 # File: forensic_engine.py   
 import piexif 
  def run_forensic_analysis(image_path):  
  # Extract Metadata  
  exif_data = piexif.load(image_path) 
  software_tag = exif_data.get("0th", {}).get(piexif.ImageIFD.Software)        
  # Run AI Model Inference 
  model = DeepfakeModel.load_weights('weights.pth')      
  prediction = model.predict(image_path)        
  return{       
  "score": prediction.confidence, 
  "metadata_flag": "Potential Manipulation" if not software_tag else "Authentic"     
  }   
