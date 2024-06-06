La función DIFF permite establecer métricas de referencia completa entre pares de imágenes, usando las métricas MSE (Mean Square Error), RMSE (Root Mean Square Error), PSNR (Peak Signal Noise Ratio) y SSIM (Structural Similarity Index).

Para ello es necesario abrir dos imágenes simultáneamente en ImageQA, no es necesario usar ningún ROI ya que las imágenes se comparan al completo.

La imagen que se muestra es un mapa SSIM donde las zonas azules representan las áreas más similares y las zonas en rojo las más diferentes.

En el mapa de diferencias SSIM se puede determinar zonas afectadas por la falta de foco en ausencia de profundidad de campo, artefactos de compresión y zonas que han perdido nitidez por la misma, ruido, etc.

Estas métricas son usadas sobretodo para estimar el deterioro de la calidad en función a una imagen de referencia al usar algoritmos de compresión con pérdida, pero, como se ha visto antes, tiene más funciones. 