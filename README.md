# Hybrid Free AI Video Generator Website

## Steps to Deploy

1. Create a GitHub repo and upload all files in this ZIP.
2. Go to Netlify, select 'New Site from Git', connect your GitHub repo, and deploy.
3. Set up Colab backend:
   - Open `Colab_Backend_Template.txt` in Google Colab.
   - Run the notebook to get a Gradio public link.
   - Replace `YOUR_COLAB_GRADIO_LINK` in `index.html` with your Gradio URL.
4. Open your deployed website URL to test Short Video (HF API) and Long Video (Colab backend).
