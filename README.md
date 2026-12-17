# LaminaMorph Web
MIC Hackathon 1.11 · research only. Synthetic demo, mask analysis and CPU prediction. Run commands at the repository root.
```
python -m pip install -r requirements.txt
python -m streamlit run app.py --server.address localhost
```
Use single-plane grayscale TIFF, PNG or challenge NXS, 8/16 bit, 512 minimum on both axes, at most 20 MP, 100 MiB per file. 16-bit intensities are linearly rescaled per image. Provide square pixel calibration. Use clean originals only. Supply masks separately (0 and 1, 255 or 65535). NeXus path entry1/measurement/event1/image1/image_2d/real for images, event2 for masks. Verify orientation and alignment manually. Review quality flags. The downloadable report includes image previews. No 3D measurements.

## Weights
Copy tools/export_E4.py to Krypton project root. Run with MICHack_env after fold 0 validation. Only run with your own trusted checkpoint. Download E4_0031.zip locally and place a copy in Drive/MyDrive/MICHack_E4. Run tools/13_SEM_E4_Colab.ipynb on GPU. Keep old E1 outputs separate.
```
python install_weights.py E4_0031.zip
python install_weights.py E4_web.zip
```
The second bundle includes both models and can also be installed alone. Restart Streamlit. Local installations are versioned by bundle type and never overwritten. Only install your own exports. Do not mix E1 and E4. TEM uses fold 0, not an ensemble. SEM is experimental and trained on one section. Within-image performance cannot establish generalization. Keep models and data outside git.
## Publishing
Push this directory only after checking licenses. Publish docs/ as the Pages site. Run app.py separately on an isolated Python host with adequate CPU/RAM. Put its HTTPS URL in appURL in docs/index.html. The public demo can run without weights. For prediction, provision weights privately on the host before startup. Do not post clinical data or weights to GitHub. Restrict access during testing. Before public uploads add request and concurrency limits, privacy and retention controls and isolate file decoding in a sandbox without secrets. File parsing is intended for trusted research files.
## Attribution
Sara Timm and Christoph Koch, challenge 1.11. https://nomad.physik.hu-berlin.de/projects/NE1mfyAZTMGXYMzBg_bhCQ
Isensee et al., nnU-Net (2021), https://doi.org/10.1038/s41592-020-01008-z

## Spatial tools
Open the sidebar workspace switcher. 2D viewer blends an optional matching mask. Multi-scale registration uses SIFT, ratio filtering and RANSAC similarities. Choose the widest field. Transforms map resized previews to mosaic pixels. Unconnected fields are listed. The mosaic prioritizes smaller transformed pixels. Serial sections accepts naturally sorted files or a multipage TIFF and a matching seed mask. Choose the seed by filename. Without a mask it renders stacked intensity surfaces. With propagation enabled it shows a subsampled point cloud. Bidirectional Farneback flow rejects round-trip errors above 2 working pixels. Inspect proposals slice by slice. There is no physical Z or 3D measurement. Spatial processing uses up to 1280 px per side, maximum 16 planes. Do not quantify preview masks. For native morphometry use the Morphometry workspace. Synthetic examples are available for registration and 3D.

## Legacy reproduction
Run python install_weights.py PATH_TO_SEM_pipeline_20261216_113256.zip locally to import the verified E1/S3 bundle. Original annotated image intensities differ from clean fields and may bias the predictions. Legacy weights are only for demonstration. Never present those metrics as clean validation. Do not commit the archive or models. Install E4 later using the instructions above. For Pages edit appURL in docs/index.html once hosted.

## Local verification
Run python -m unittest. Python 3.11 or 3.12 recommended. Only publish this source folder, after reviewing licensing. No credentials, datasets or weights needed for synthetic demos.
