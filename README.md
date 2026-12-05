## WikiArt Style Classification + Explainable AI

This project trains neural networks to recognize the art style of a painting (Impressionism, Cubism, Baroque, Pop Art… 20 styles in total) using about 10,000 paintings from WikiArt.

We compare two approaches: a simple neural network that only uses a painting's colors and date, and a deep CNN (ResNet18) that looks at the image itself.

Beyond accuracy, the main goal is to understand why the models make their predictions. We use explainable AI methods (SHAP, partial dependence plots, Grad-CAM, Integrated Gradients) to see which features or which parts of a painting drive each decision, and to check that these explanations can be trusted.