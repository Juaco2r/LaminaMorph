# LaminaMorph Web

## LaminaMorph 1.1

[Open the app](https://laminamorph.streamlit.app/) or run locally with Python 3.11. Install requirements with `python -m pip install -r requirements.txt` and start with `python -m streamlit run app.py`.

### Try the six workspaces

- **AI Research Studio** accepts one or more grayscale images. Drop files and ask “Segment these images”. Supply the modality and native pixel size when prompted. Use “TEM, 5.51 nm/px” only for fields with that calibration. For mixed batches, reply separately, for example “#1: TEM 5.51 nm/px”. Ask “Show a histogram and P90 map” or “Compare quadrants”. Results are per field. Start a new conversation to change inputs.
- **Morphometry** offers a synthetic demo, Predict and Extract from annotated. In Predict, select Validate prediction to compare with a separate binary reference or the same NeXus event2. Confirm image alignment and annotation completeness. Red marks false positives, blue marks false negatives and green marks agreement.
- **Annotate** lets you brush, erase and fill closed contours. Prepare and download a new NeXus snapshot after every edit. The copy preserves the original metadata. Only use a clean event1 for prediction.
- **2D viewer**, **Multi-scale registration** and **Serial sections · 3D** support overlay review, field alignment and propagation. Inspect proposed masks before measuring them.

### Models and limitations

The app retrieves the [v1.0.0 model bundles](https://github.com/Juaco2r/LaminaMorph/releases/tag/v1.0.0) on demand and checks them against the manifest. No training data are required for inference. E6 TEM used all nine annotated fields. E4 SEM adapts to one labeled section. Neither has independent performance estimates here. Earlier two-fold experiments achieved mean per-field Dice of 49.3% (E4) and 48.6% (E5). Review segmentation errors before interpreting measurements.

Python estimates full mask width as twice the centerline distance to background at eligible points. Spatial samples are correlated. An apparent gap may be a segmentation error.

### Optional AI

Use authorized, de-identified files only. Streamlit processes uploads on its host. Local tools use English and Spanish keywords. Claude requires server-side ANTHROPIC_API_KEY and LAMINA_AI_ACCESS_CODE (at least nine characters). Keep both outside Git. With consent the app can share questions, measurements, recent exchanges and optional resized previews with Anthropic. Avoid identifiers. Treat interpretations as research suggestions. Run tests with `python -m unittest`.

## Earlier project documentation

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
