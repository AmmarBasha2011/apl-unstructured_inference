# مكتبة unstructured_inference للغة APL

مكتبة unstructured_inference للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `unstructured_inference`.

## التثبيت

```
عمار مكتبة تحميل unstructured_inference
```

أو من داخل مشروعك:

```apl
استورد unstructured_inference
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `unstructured_inference`، فلازم تكون متسطبة:

```
pip install unstructured_inference
```

## الكلمات اللي بتضيفها

**187 عنصراً عربياً** (الدوال: 150، الثوابت: 37).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `ونستروكتوريد_ينفيرينك_إعداد_ينفيرينك_إعداد` | `unstructured_inference.config.InferenceConfig` | دالة |
| `ونستروكتوريد_ينفيرينك_فيسواليز_دراو_بوكس` | `unstructured_inference.visualize.draw_bbox` | دالة |
| `ونستروكتوريد_ينفيرينك_فيسواليز_شو_بلوت` | `unstructured_inference.visualize.show_plot` | دالة |
| `ونستروكتوريد_ينفيرينك_كونستانتس_ساورك` | `unstructured_inference.constants.Source` | دالة |
| `ونستروكتوريد_ينفيرينك_كونستانتس_هل_يكستراكتيد` | `unstructured_inference.constants.IsExtracted` | دالة |
| `ونستروكتوريد_ينفيرينك_كونستانتس_يليمينت_نوع` | `unstructured_inference.constants.ElementType` | دالة |
| `ونستروكتوريد_ينفيرينك_لوجير_ترانسلات_سجل_ليفيل` | `unstructured_inference.logger.translate_log_level` | دالة |
| `ونستروكتوريد_ينفيرينك_ماث_ساف_ديفيسيون` | `unstructured_inference.math.safe_division` | دالة |
| `ونستروكتوريد_ينفيرينك_موديلس_أساس_جلب_افتراضي_موديل_مابينجس` | `unstructured_inference.models.base.get_default_model_mappings` | دالة |
| `ونستروكتوريد_ينفيرينك_موديلس_أساس_جلب_موديل` | `unstructured_inference.models.base.get_model` | دالة |
| `ونستروكتوريد_ينفيرينك_موديلس_أساس_ريجيستير_جديد_موديل` | `unstructured_inference.models.base.register_new_model` | دالة |
| `ونستروكتوريد_ينفيرينك_موديلس_أساس_موديلس` | `unstructured_inference.models.base.Models` | دالة |
| `ونستروكتوريد_ينفيرينك_موديلس_أساس_ونكنون_موديل_استثناء` | `unstructured_inference.models.base.UnknownModelException` | دالة |
| `ونستروكتوريد_ينفيرينك_موديلس_تابل_بوستبروسيس_ابلي_ثريشولد` | `unstructured_inference.models.table_postprocess.apply_threshold` | دالة |
| `ونستروكتوريد_ينفيرينك_موديلس_تابل_بوستبروسيس_احذف_سوبيرسيل_وفيرلاب` | `unstructured_inference.models.table_postprocess.remove_supercell_overlap` | دالة |
| `ونستروكتوريد_ينفيرينك_موديلس_تابل_بوستبروسيس_احذف_وبجيكتس_ويثاوت_كونتينت` | `unstructured_inference.models.table_postprocess.remove_objects_without_content` | دالة |
| `ونستروكتوريد_ينفيرينك_موديلس_تابل_بوستبروسيس_اليجن_روس` | `unstructured_inference.models.table_postprocess.align_rows` | دالة |
| `ونستروكتوريد_ينفيرينك_موديلس_تابل_بوستبروسيس_اليجن_سوبيرسيلس` | `unstructured_inference.models.table_postprocess.align_supercells` | دالة |
| `ونستروكتوريد_ينفيرينك_موديلس_تابل_بوستبروسيس_اليجن_كولومنس` | `unstructured_inference.models.table_postprocess.align_columns` | دالة |
| `ونستروكتوريد_ينفيرينك_موديلس_تابل_بوستبروسيس_جلب_بوكس_سبان_سوبسيت` | `unstructured_inference.models.table_postprocess.get_bbox_span_subset` | دالة |
| `ونستروكتوريد_ينفيرينك_موديلس_تابل_بوستبروسيس_رتّب_وبجيكتس_توب_إلى_بوتوم` | `unstructured_inference.models.table_postprocess.sort_objects_top_to_bottom` | دالة |
| `ونستروكتوريد_ينفيرينك_موديلس_تابل_بوستبروسيس_رتّب_وبجيكتس_حسب_سكور` | `unstructured_inference.models.table_postprocess.sort_objects_by_score` | دالة |
| `ونستروكتوريد_ينفيرينك_موديلس_تابل_بوستبروسيس_رتّب_وبجيكتس_يسار_إلى_يمين` | `unstructured_inference.models.table_postprocess.sort_objects_left_to_right` | دالة |
| `ونستروكتوريد_ينفيرينك_موديلس_تابل_بوستبروسيس_ريفين_روس` | `unstructured_inference.models.table_postprocess.refine_rows` | دالة |
| `ونستروكتوريد_ينفيرينك_موديلس_تابل_بوستبروسيس_ريفين_كولومنس` | `unstructured_inference.models.table_postprocess.refine_columns` | دالة |
| `ونستروكتوريد_ينفيرينك_موديلس_تابل_بوستبروسيس_ريكت` | `unstructured_inference.models.table_postprocess.Rect` | دالة |
| `ونستروكتوريد_ينفيرينك_موديلس_تابل_بوستبروسيس_ريكت_تضمين_ريكت` | `unstructured_inference.models.table_postprocess.Rect.include_rect` | دالة |
| `ونستروكتوريد_ينفيرينك_موديلس_تابل_بوستبروسيس_ريكت_جلب_اري` | `unstructured_inference.models.table_postprocess.Rect.get_area` | دالة |
| `ونستروكتوريد_ينفيرينك_موديلس_تابل_بوستبروسيس_ريكت_جلب_بوكس` | `unstructured_inference.models.table_postprocess.Rect.get_bbox` | دالة |
| `ونستروكتوريد_ينفيرينك_موديلس_تابل_بوستبروسيس_ريكت_ينتيرسيكت` | `unstructured_inference.models.table_postprocess.Rect.intersect` | دالة |
| `ونستروكتوريد_ينفيرينك_موديلس_تابل_بوستبروسيس_سلوت_ينتو_كونتينيرس` | `unstructured_inference.models.table_postprocess.slot_into_containers` | دالة |
| `ونستروكتوريد_ينفيرينك_موديلس_تابل_بوستبروسيس_نمس` | `unstructured_inference.models.table_postprocess.nms` | دالة |
| `ونستروكتوريد_ينفيرينك_موديلس_تابل_بوستبروسيس_نمس_حسب_كونتينمينت` | `unstructured_inference.models.table_postprocess.nms_by_containment` | دالة |
| `ونستروكتوريد_ينفيرينك_موديلس_تابل_بوستبروسيس_نمس_سوبيرسيلس` | `unstructured_inference.models.table_postprocess.nms_supercells` | دالة |
| `ونستروكتوريد_ينفيرينك_موديلس_تابل_بوستبروسيس_هيدير_سوبيرسيل_تري` | `unstructured_inference.models.table_postprocess.header_supercell_tree` | دالة |
| `ونستروكتوريد_ينفيرينك_موديلس_تابل_بوستبروسيس_وفيرلابس` | `unstructured_inference.models.table_postprocess.overlaps` | دالة |
| `ونستروكتوريد_ينفيرينك_موديلس_تابل_بوستبروسيس_يكستراكت_نص_فروم_سبانس` | `unstructured_inference.models.table_postprocess.extract_text_from_spans` | دالة |
| `ونستروكتوريد_ينفيرينك_موديلس_تابل_بوستبروسيس_يكستراكت_نص_ينسيد_بوكس` | `unstructured_inference.models.table_postprocess.extract_text_inside_bbox` | دالة |
| `ونستروكتوريد_ينفيرينك_موديلس_تابليس_ابلي_ثريشولدس_عند_وبجيكتس` | `unstructured_inference.models.tables.apply_thresholds_on_objects` | دالة |
| `ونستروكتوريد_ينفيرينك_موديلس_تابليس_اليجن_هيديرس` | `unstructured_inference.models.tables.align_headers` | دالة |
| `ونستروكتوريد_ينفيرينك_موديلس_تابليس_اوتبوتس_إلى_وبجيكتس` | `unstructured_inference.models.tables.outputs_to_objects` | دالة |
| `ونستروكتوريد_ينفيرينك_موديلس_تابليس_بوكس_كسيوه_إلى_كسيكسي` | `unstructured_inference.models.tables.box_cxcywh_to_xyxy` | دالة |
| `ونستروكتوريد_ينفيرينك_موديلس_تابليس_جلب_كلاس_طبّق` | `unstructured_inference.models.tables.get_class_map` | دالة |
| `ونستروكتوريد_ينفيرينك_موديلس_تابليس_حمّل_اجينت` | `unstructured_inference.models.tables.load_agent` | دالة |
| `ونستروكتوريد_ينفيرينك_موديلس_تابليس_ريسكال_بوكسيس` | `unstructured_inference.models.tables.rescale_bboxes` | دالة |
| `ونستروكتوريد_ينفيرينك_موديلس_تابليس_ريفين_تابل_ستروكتور` | `unstructured_inference.models.tables.refine_table_structure` | دالة |
| `ونستروكتوريد_ينفيرينك_موديلس_تابليس_ريكوجنيز` | `unstructured_inference.models.tables.recognize` | دالة |
| `ونستروكتوريد_ينفيرينك_موديلس_تابليس_زوم_يماج` | `unstructured_inference.models.tables.zoom_image` | دالة |
| `ونستروكتوريد_ينفيرينك_موديلس_تابليس_ستروكتور_إلى_سيلس` | `unstructured_inference.models.tables.structure_to_cells` | دالة |
| `ونستروكتوريد_ينفيرينك_موديلس_تابليس_سيلس_إلى_هتمل` | `unstructured_inference.models.tables.cells_to_html` | دالة |
| `ونستروكتوريد_ينفيرينك_موديلس_تابليس_فيل_سيلس` | `unstructured_inference.models.tables.fill_cells` | دالة |
| `ونستروكتوريد_ينفيرينك_موديلس_تابليس_كومبوت_كونفيدينك_سكور` | `unstructured_inference.models.tables.compute_confidence_score` | دالة |
| `ونستروكتوريد_ينفيرينك_موديلس_تابليس_وبجيكتس_إلى_ستروكتوريس` | `unstructured_inference.models.tables.objects_to_structures` | دالة |
| `ونستروكتوريد_ينفيرينك_موديلس_تابليس_ونستروكتوريد_تابل_ترانسفورمير_موديل` | `unstructured_inference.models.tables.UnstructuredTableTransformerModel` | دالة |
| `ونستروكتوريد_ينفيرينك_موديلس_تابليس_ونستروكتوريد_تابل_ترانسفورمير_موديل_بريديكت` | `unstructured_inference.models.tables.UnstructuredTableTransformerModel.predict` | دالة |
| `ونستروكتوريد_ينفيرينك_موديلس_تابليس_ونستروكتوريد_تابل_ترانسفورمير_موديل_جلب_ستروكتور` | `unstructured_inference.models.tables.UnstructuredTableTransformerModel.get_structure` | دالة |
| `ونستروكتوريد_ينفيرينك_موديلس_تابليس_ونستروكتوريد_تابل_ترانسفورمير_موديل_شغّل_بريديكتيون` | `unstructured_inference.models.tables.UnstructuredTableTransformerModel.run_prediction` | دالة |
| `ونستروكتوريد_ينفيرينك_موديلس_تابليس_ونستروكتوريد_تابل_ترانسفورمير_موديل_ينيتياليز` | `unstructured_inference.models.tables.UnstructuredTableTransformerModel.initialize` | دالة |
| `ونستروكتوريد_ينفيرينك_موديلس_تابليس_يوب` | `unstructured_inference.models.tables.iob` | دالة |
| `ونستروكتوريد_ينفيرينك_موديلس_ديتيكترون_2_ونكس_ونستروكتوريد_ديتيكترون_ONNX_موديل` | `unstructured_inference.models.detectron2onnx.UnstructuredDetectronONNXModel` | دالة |
| `ونستروكتوريد_ينفيرينك_موديلس_ديتيكترون_2_ونكس_ونستروكتوريد_ديتيكترون_ONNX_موديل_بريبروسيس` | `unstructured_inference.models.detectron2onnx.UnstructuredDetectronONNXModel.preprocess` | دالة |
| `ونستروكتوريد_ينفيرينك_موديلس_ديتيكترون_2_ونكس_ونستروكتوريد_ديتيكترون_ONNX_موديل_بريديكت` | `unstructured_inference.models.detectron2onnx.UnstructuredDetectronONNXModel.predict` | دالة |
| `ونستروكتوريد_ينفيرينك_موديلس_ديتيكترون_2_ونكس_ونستروكتوريد_ديتيكترون_ONNX_موديل_بوستبروسيس` | `unstructured_inference.models.detectron2onnx.UnstructuredDetectronONNXModel.postprocess` | دالة |
| `ونستروكتوريد_ينفيرينك_موديلس_ديتيكترون_2_ونكس_ونستروكتوريد_ديتيكترون_ONNX_موديل_ينيتياليز` | `unstructured_inference.models.detectron2onnx.UnstructuredDetectronONNXModel.initialize` | دالة |
| `ونستروكتوريد_ينفيرينك_موديلس_ونستروكتوريدموديل_موديل_نوت_ينيتياليزيد_خطأ` | `unstructured_inference.models.unstructuredmodel.ModelNotInitializedError` | دالة |
| `ونستروكتوريد_ينفيرينك_موديلس_ونستروكتوريدموديل_ونستروكتوريد_موديل` | `unstructured_inference.models.unstructuredmodel.UnstructuredModel` | دالة |
| `ونستروكتوريد_ينفيرينك_موديلس_ونستروكتوريدموديل_ونستروكتوريد_موديل_بريديكت` | `unstructured_inference.models.unstructuredmodel.UnstructuredModel.predict` | دالة |
| `ونستروكتوريد_ينفيرينك_موديلس_ونستروكتوريدموديل_ونستروكتوريد_موديل_ينيتياليز` | `unstructured_inference.models.unstructuredmodel.UnstructuredModel.initialize` | دالة |
| `ونستروكتوريد_ينفيرينك_موديلس_ونستروكتوريدموديل_ونستروكتوريد_وبجيكت_ديتيكتيون_موديل` | `unstructured_inference.models.unstructuredmodel.UnstructuredObjectDetectionModel` | دالة |
| `ونستروكتوريد_ينفيرينك_موديلس_ونستروكتوريدموديل_ونستروكتوريد_وبجيكت_ديتيكتيون_موديل_بريديكت` | `unstructured_inference.models.unstructuredmodel.UnstructuredObjectDetectionModel.predict` | دالة |
| `ونستروكتوريد_ينفيرينك_موديلس_ونستروكتوريدموديل_ونستروكتوريد_وبجيكت_ديتيكتيون_موديل_ديدوبليكات_ديتيكتيد_يليمينتس` | `unstructured_inference.models.unstructuredmodel.UnstructuredObjectDetectionModel.deduplicate_detected_elements` | دالة |
| `ونستروكتوريد_ينفيرينك_موديلس_ونستروكتوريدموديل_ونستروكتوريد_وبجيكت_ديتيكتيون_موديل_كلين_نوع` | `unstructured_inference.models.unstructuredmodel.UnstructuredObjectDetectionModel.clean_type` | دالة |
| `ونستروكتوريد_ينفيرينك_موديلس_ونستروكتوريدموديل_ونستروكتوريد_وبجيكت_ديتيكتيون_موديل_ينهانك_ريجيونس` | `unstructured_inference.models.unstructuredmodel.UnstructuredObjectDetectionModel.enhance_regions` | دالة |
| `ونستروكتوريد_ينفيرينك_موديلس_ونستروكتوريدموديل_ونستروكتوريد_يليمينت_يكستراكتيون_موديل` | `unstructured_inference.models.unstructuredmodel.UnstructuredElementExtractionModel` | دالة |
| `ونستروكتوريد_ينفيرينك_موديلس_ونستروكتوريدموديل_ونستروكتوريد_يليمينت_يكستراكتيون_موديل_بريديكت` | `unstructured_inference.models.unstructuredmodel.UnstructuredElementExtractionModel.predict` | دالة |
| `ونستروكتوريد_ينفيرينك_موديلس_يفال_افتراضي_توكينيزير` | `unstructured_inference.models.eval.default_tokenizer` | دالة |
| `ونستروكتوريد_ينفيرينك_موديلس_يفال_كومبار_كونتينتس_اس_دف` | `unstructured_inference.models.eval.compare_contents_as_df` | دالة |
| `ونستروكتوريد_ينفيرينك_موديلس_يولوكس_بريبروسيس` | `unstructured_inference.models.yolox.preprocess` | دالة |
| `ونستروكتوريد_ينفيرينك_موديلس_يولوكس_ديمو_بوستبروسيس` | `unstructured_inference.models.yolox.demo_postprocess` | دالة |
| `ونستروكتوريد_ينفيرينك_موديلس_يولوكس_مولتيكلاس_نمس` | `unstructured_inference.models.yolox.multiclass_nms` | دالة |
| `ونستروكتوريد_ينفيرينك_موديلس_يولوكس_مولتيكلاس_نمس_كلاس_اجنوستيك` | `unstructured_inference.models.yolox.multiclass_nms_class_agnostic` | دالة |
| `ونستروكتوريد_ينفيرينك_موديلس_يولوكس_نمس` | `unstructured_inference.models.yolox.nms` | دالة |
| `ونستروكتوريد_ينفيرينك_موديلس_يولوكس_ونستروكتوريد_يولو_X_موديل` | `unstructured_inference.models.yolox.UnstructuredYoloXModel` | دالة |
| `ونستروكتوريد_ينفيرينك_موديلس_يولوكس_ونستروكتوريد_يولو_X_موديل_بريديكت` | `unstructured_inference.models.yolox.UnstructuredYoloXModel.predict` | دالة |
| `ونستروكتوريد_ينفيرينك_موديلس_يولوكس_ونستروكتوريد_يولو_X_موديل_يماج_بروسيسينج` | `unstructured_inference.models.yolox.UnstructuredYoloXModel.image_processing` | دالة |
| `ونستروكتوريد_ينفيرينك_موديلس_يولوكس_ونستروكتوريد_يولو_X_موديل_ينيتياليز` | `unstructured_inference.models.yolox.UnstructuredYoloXModel.initialize` | دالة |
| `ونستروكتوريد_ينفيرينك_وتيلس_ML_ستريبير` | `unstructured_inference.utils.MLStripper` | دالة |
| `ونستروكتوريد_ينفيرينك_وتيلس_ML_ستريبير_جلب_بيانات` | `unstructured_inference.utils.MLStripper.get_data` | دالة |
| `ونستروكتوريد_ينفيرينك_وتيلس_ML_ستريبير_هاندل_بيانات` | `unstructured_inference.utils.MLStripper.handle_data` | دالة |
| `ونستروكتوريد_ينفيرينك_وتيلس_تاج` | `unstructured_inference.utils.tag` | دالة |
| `ونستروكتوريد_ينفيرينك_وتيلس_حشو_يماج_ويث_باكجراوند_كولور` | `unstructured_inference.utils.pad_image_with_background_color` | دالة |
| `ونستروكتوريد_ينفيرينك_وتيلس_دونلود_يف_نيديد_اند_جلب_لوكال_مسار` | `unstructured_inference.utils.download_if_needed_and_get_local_path` | دالة |
| `ونستروكتوريد_ينفيرينك_وتيلس_ستريب_تاجس` | `unstructured_inference.utils.strip_tags` | دالة |
| `ونستروكتوريد_ينفيرينك_وتيلس_كسول_قاموس` | `unstructured_inference.utils.LazyDict` | دالة |
| `ونستروكتوريد_ينفيرينك_وتيلس_كسول_يفالوات_معلومات` | `unstructured_inference.utils.LazyEvaluateInfo` | دالة |
| `ونستروكتوريد_ينفيرينك_ينفيرينك_بدف_يماج_بدف_ريندير_تو_لارج_خطأ` | `unstructured_inference.inference.pdf_image.PdfRenderTooLargeError` | دالة |
| `ونستروكتوريد_ينفيرينك_ينفيرينك_بدف_يماج_كونفيرت_بدف_إلى_يماج` | `unstructured_inference.inference.pdf_image.convert_pdf_to_image` | دالة |
| `ونستروكتوريد_ينفيرينك_ينفيرينك_لياوت_باج_لياوت` | `unstructured_inference.inference.layout.PageLayout` | دالة |
| `ونستروكتوريد_ينفيرينك_ينفيرينك_لياوت_باج_لياوت_انوتات` | `unstructured_inference.inference.layout.PageLayout.annotate` | دالة |
| `ونستروكتوريد_ينفيرينك_ينفيرينك_لياوت_باج_لياوت_جلب_يليمينتس_وسينج_يماج_يكستراكتيون` | `unstructured_inference.inference.layout.PageLayout.get_elements_using_image_extraction` | دالة |
| `ونستروكتوريد_ينفيرينك_ينفيرينك_لياوت_باج_لياوت_جلب_يليمينتس_ويث_ديتيكتيون_موديل` | `unstructured_inference.inference.layout.PageLayout.get_elements_with_detection_model` | دالة |
| `ونستروكتوريد_ينفيرينك_ينفيرينك_لياوت_باج_لياوت_فروم_يماج` | `unstructured_inference.inference.layout.PageLayout.from_image` | دالة |
| `ونستروكتوريد_ينفيرينك_ينفيرينك_لياوت_باج_لياوت_يليمينتس` | `unstructured_inference.inference.layout.PageLayout.elements` | دالة |
| `ونستروكتوريد_ينفيرينك_ينفيرينك_لياوت_بروسيس_بيانات_ويث_موديل` | `unstructured_inference.inference.layout.process_data_with_model` | دالة |
| `ونستروكتوريد_ينفيرينك_ينفيرينك_لياوت_بروسيس_ملف_ويث_موديل` | `unstructured_inference.inference.layout.process_file_with_model` | دالة |
| `ونستروكتوريد_ينفيرينك_ينفيرينك_لياوت_دوكومينت_لياوت` | `unstructured_inference.inference.layout.DocumentLayout` | دالة |
| `ونستروكتوريد_ينفيرينك_ينفيرينك_لياوت_دوكومينت_لياوت_فروم_باجيس` | `unstructured_inference.inference.layout.DocumentLayout.from_pages` | دالة |
| `ونستروكتوريد_ينفيرينك_ينفيرينك_لياوت_دوكومينت_لياوت_فروم_ملف` | `unstructured_inference.inference.layout.DocumentLayout.from_file` | دالة |
| `ونستروكتوريد_ينفيرينك_ينفيرينك_لياوت_دوكومينت_لياوت_فروم_يماج_ملف` | `unstructured_inference.inference.layout.DocumentLayout.from_image_file` | دالة |
| `ونستروكتوريد_ينفيرينك_ينفيرينك_لياوتيليمينت_تابل_سيلس_إلى_داتافرام` | `unstructured_inference.inference.layoutelement.table_cells_to_dataframe` | دالة |
| `ونستروكتوريد_ينفيرينك_ينفيرينك_لياوتيليمينت_تقاطع_اريس_بيتوين_كوردس` | `unstructured_inference.inference.layoutelement.intersection_areas_between_coords` | دالة |
| `ونستروكتوريد_ينفيرينك_ينفيرينك_لياوتيليمينت_سيبارات` | `unstructured_inference.inference.layoutelement.separate` | دالة |
| `ونستروكتوريد_ينفيرينك_ينفيرينك_لياوتيليمينت_قسّم_جراوبس_فروم_ريجيونس` | `unstructured_inference.inference.layoutelement.partition_groups_from_regions` | دالة |
| `ونستروكتوريد_ينفيرينك_ينفيرينك_لياوتيليمينت_كلين_لياوتيليمينتس` | `unstructured_inference.inference.layoutelement.clean_layoutelements` | دالة |
| `ونستروكتوريد_ينفيرينك_ينفيرينك_لياوتيليمينت_كلين_لياوتيليمينتس_فور_كلاس` | `unstructured_inference.inference.layoutelement.clean_layoutelements_for_class` | دالة |
| `ونستروكتوريد_ينفيرينك_ينفيرينك_لياوتيليمينت_لياوت_يليمينت` | `unstructured_inference.inference.layoutelement.LayoutElement` | دالة |
| `ونستروكتوريد_ينفيرينك_ينفيرينك_لياوتيليمينت_لياوت_يليمينت_إلى_قاموس` | `unstructured_inference.inference.layoutelement.LayoutElement.to_dict` | دالة |
| `ونستروكتوريد_ينفيرينك_ينفيرينك_لياوتيليمينت_لياوت_يليمينت_فروم_ريجيون` | `unstructured_inference.inference.layoutelement.LayoutElement.from_region` | دالة |
| `ونستروكتوريد_ينفيرينك_ينفيرينك_لياوتيليمينت_لياوت_يليمينت_فروم_كوردس` | `unstructured_inference.inference.layoutelement.LayoutElement.from_coords` | دالة |
| `ونستروكتوريد_ينفيرينك_ينفيرينك_لياوتيليمينت_لياوت_يليمينتس` | `unstructured_inference.inference.layoutelement.LayoutElements` | دالة |
| `ونستروكتوريد_ينفيرينك_ينفيرينك_لياوتيليمينت_لياوت_يليمينتس_تكرار_يليمينتس` | `unstructured_inference.inference.layoutelement.LayoutElements.iter_elements` | دالة |
| `ونستروكتوريد_ينفيرينك_ينفيرينك_لياوتيليمينت_لياوت_يليمينتس_شريحة` | `unstructured_inference.inference.layoutelement.LayoutElements.slice` | دالة |
| `ونستروكتوريد_ينفيرينك_ينفيرينك_لياوتيليمينت_لياوت_يليمينتس_فروم_قائمة` | `unstructured_inference.inference.layoutelement.LayoutElements.from_list` | دالة |
| `ونستروكتوريد_ينفيرينك_ينفيرينك_لياوتيليمينت_لياوت_يليمينتس_كونكاتينات` | `unstructured_inference.inference.layoutelement.LayoutElements.concatenate` | دالة |
| `ونستروكتوريد_ينفيرينك_ينفيرينك_يليمينتس_جرو_ريجيون_إلى_طابق_ريجيون` | `unstructured_inference.inference.elements.grow_region_to_match_region` | دالة |
| `ونستروكتوريد_ينفيرينك_ينفيرينك_يليمينتس_ريجيون_باوندينج_بوكسيس_ار_الموست_ث_سام` | `unstructured_inference.inference.elements.region_bounding_boxes_are_almost_the_same` | دالة |
| `ونستروكتوريد_ينفيرينك_ينفيرينك_يليمينتس_ريكتانجل` | `unstructured_inference.inference.elements.Rectangle` | دالة |
| `ونستروكتوريد_ينفيرينك_ينفيرينك_يليمينتس_ريكتانجل_تقاطع` | `unstructured_inference.inference.elements.Rectangle.intersection` | دالة |
| `ونستروكتوريد_ينفيرينك_ينفيرينك_يليمينتس_ريكتانجل_تقاطع_وفير_اتحاد` | `unstructured_inference.inference.elements.Rectangle.intersection_over_union` | دالة |
| `ونستروكتوريد_ينفيرينك_ينفيرينك_يليمينتس_ريكتانجل_تقاطع_وفير_مينيموم` | `unstructured_inference.inference.elements.Rectangle.intersection_over_minimum` | دالة |
| `ونستروكتوريد_ينفيرينك_ينفيرينك_يليمينتس_ريكتانجل_حشو` | `unstructured_inference.inference.elements.Rectangle.pad` | دالة |
| `ونستروكتوريد_ينفيرينك_ينفيرينك_يليمينتس_ريكتانجل_فباد` | `unstructured_inference.inference.elements.Rectangle.vpad` | دالة |
| `ونستروكتوريد_ينفيرينك_ينفيرينك_يليمينتس_ريكتانجل_هباد` | `unstructured_inference.inference.elements.Rectangle.hpad` | دالة |
| `ونستروكتوريد_ينفيرينك_ينفيرينك_يليمينتس_ريكتانجل_هل_الموست_سوبريجيون_من` | `unstructured_inference.inference.elements.Rectangle.is_almost_subregion_of` | دالة |
| `ونستروكتوريد_ينفيرينك_ينفيرينك_يليمينتس_ريكتانجل_هل_ديسجوينت` | `unstructured_inference.inference.elements.Rectangle.is_disjoint` | دالة |
| `ونستروكتوريد_ينفيرينك_ينفيرينك_يليمينتس_ريكتانجل_هل_ين` | `unstructured_inference.inference.elements.Rectangle.is_in` | دالة |
| `ونستروكتوريد_ينفيرينك_ينفيرينك_يليمينتس_ريكتانجل_ينتيرسيكتس` | `unstructured_inference.inference.elements.Rectangle.intersects` | دالة |
| `ونستروكتوريد_ينفيرينك_ينفيرينك_يليمينتس_كوردس_ينتيرسيكتيونس` | `unstructured_inference.inference.elements.coords_intersections` | دالة |
| `ونستروكتوريد_ينفيرينك_ينفيرينك_يليمينتس_مينيمال_كونتينينج_ريجيون` | `unstructured_inference.inference.elements.minimal_containing_region` | دالة |
| `ونستروكتوريد_ينفيرينك_ينفيرينك_يليمينتس_نص_ريجيون` | `unstructured_inference.inference.elements.TextRegion` | دالة |
| `ونستروكتوريد_ينفيرينك_ينفيرينك_يليمينتس_نص_ريجيون_فروم_كوردس` | `unstructured_inference.inference.elements.TextRegion.from_coords` | دالة |
| `ونستروكتوريد_ينفيرينك_ينفيرينك_يليمينتس_نص_ريجيونس` | `unstructured_inference.inference.elements.TextRegions` | دالة |
| `ونستروكتوريد_ينفيرينك_ينفيرينك_يليمينتس_نص_ريجيونس_اريس` | `unstructured_inference.inference.elements.TextRegions.areas` | دالة |
| `ونستروكتوريد_ينفيرينك_ينفيرينك_يليمينتس_نص_ريجيونس_اس_قائمة` | `unstructured_inference.inference.elements.TextRegions.as_list` | دالة |
| `ونستروكتوريد_ينفيرينك_ينفيرينك_يليمينتس_نص_ريجيونس_تكرار_يليمينتس` | `unstructured_inference.inference.elements.TextRegions.iter_elements` | دالة |
| `ونستروكتوريد_ينفيرينك_ينفيرينك_يليمينتس_نص_ريجيونس_شريحة` | `unstructured_inference.inference.elements.TextRegions.slice` | دالة |
| `ونستروكتوريد_ينفيرينك_ينفيرينك_يليمينتس_نص_ريجيونس_فروم_قائمة` | `unstructured_inference.inference.elements.TextRegions.from_list` | دالة |
| `ونستروكتوريد_ينفيرينك_ينفيرينك_يليمينتس_يماج_نص_ريجيون` | `unstructured_inference.inference.elements.ImageTextRegion` | دالة |
| `ونستروكتوريد_ينفيرينك_ينفيرينك_يليمينتس_يمبيديد_نص_ريجيون` | `unstructured_inference.inference.elements.EmbeddedTextRegion` | دالة |
| `ونستروكتوريد_ينفيرينك_ينفيرينك_يليمينتس_ينتيرسيكتيونس` | `unstructured_inference.inference.elements.intersections` | دالة |
| `ونستروكتوريد_ينفيرينك_كونستانتس_FULL_PAGE_ريجيون_ثريشولد` | `unstructured_inference.constants.FULL_PAGE_REGION_THRESHOLD` | ثابت |
| `ونستروكتوريد_ينفيرينك_كونستانتس_PDF_بوينتس_PER_INCH` | `unstructured_inference.constants.PDF_POINTS_PER_INCH` | ثابت |
| `ونستروكتوريد_ينفيرينك_كونستانتس_تيسيراكت_TEXT_هيغت` | `unstructured_inference.constants.TESSERACT_TEXT_HEIGHT` | ثابت |
| `ونستروكتوريد_ينفيرينك_كونستانتس_يليمينت_نوع_CHECK_BOX_تشيكيد` | `unstructured_inference.constants.ElementType.CHECK_BOX_CHECKED` | ثابت |
| `ونستروكتوريد_ينفيرينك_كونستانتس_يليمينت_نوع_CHECK_BOX_ونتشيكيد` | `unstructured_inference.constants.ElementType.CHECK_BOX_UNCHECKED` | ثابت |
| `ونستروكتوريد_ينفيرينك_كونستانتس_يليمينت_نوع_CODE_سنيبيت` | `unstructured_inference.constants.ElementType.CODE_SNIPPET` | ثابت |
| `ونستروكتوريد_ينفيرينك_كونستانتس_يليمينت_نوع_FORM` | `unstructured_inference.constants.ElementType.FORM` | ثابت |
| `ونستروكتوريد_ينفيرينك_كونستانتس_يليمينت_نوع_IMAGE` | `unstructured_inference.constants.ElementType.IMAGE` | ثابت |
| `ونستروكتوريد_ينفيرينك_كونستانتس_يليمينت_نوع_LIST` | `unstructured_inference.constants.ElementType.LIST` | ثابت |
| `ونستروكتوريد_ينفيرينك_كونستانتس_يليمينت_نوع_LIST_ITEM` | `unstructured_inference.constants.ElementType.LIST_ITEM` | ثابت |
| `ونستروكتوريد_ينفيرينك_كونستانتس_يليمينت_نوع_OTHER` | `unstructured_inference.constants.ElementType.OTHER` | ثابت |
| `ونستروكتوريد_ينفيرينك_كونستانتس_يليمينت_نوع_PAGE_BREAK` | `unstructured_inference.constants.ElementType.PAGE_BREAK` | ثابت |
| `ونستروكتوريد_ينفيرينك_كونستانتس_يليمينت_نوع_PAGE_رقم` | `unstructured_inference.constants.ElementType.PAGE_NUMBER` | ثابت |
| `ونستروكتوريد_ينفيرينك_كونستانتس_يليمينت_نوع_PAGE_فوتير` | `unstructured_inference.constants.ElementType.PAGE_FOOTER` | ثابت |
| `ونستروكتوريد_ينفيرينك_كونستانتس_يليمينت_نوع_PAGE_هيدير` | `unstructured_inference.constants.ElementType.PAGE_HEADER` | ثابت |
| `ونستروكتوريد_ينفيرينك_كونستانتس_يليمينت_نوع_RADIO_بوتون_تشيكيد` | `unstructured_inference.constants.ElementType.RADIO_BUTTON_CHECKED` | ثابت |
| `ونستروكتوريد_ينفيرينك_كونستانتس_يليمينت_نوع_RADIO_بوتون_ونتشيكيد` | `unstructured_inference.constants.ElementType.RADIO_BUTTON_UNCHECKED` | ثابت |
| `ونستروكتوريد_ينفيرينك_كونستانتس_يليمينت_نوع_TABLE` | `unstructured_inference.constants.ElementType.TABLE` | ثابت |
| `ونستروكتوريد_ينفيرينك_كونستانتس_يليمينت_نوع_TEXT` | `unstructured_inference.constants.ElementType.TEXT` | ثابت |
| `ونستروكتوريد_ينفيرينك_كونستانتس_يليمينت_نوع_TITLE` | `unstructured_inference.constants.ElementType.TITLE` | ثابت |
| `ونستروكتوريد_ينفيرينك_كونستانتس_يليمينت_نوع_باراجراف` | `unstructured_inference.constants.ElementType.PARAGRAPH` | ثابت |
| `ونستروكتوريد_ينفيرينك_كونستانتس_يليمينت_نوع_باراجراف_IN_FORM` | `unstructured_inference.constants.ElementType.PARAGRAPH_IN_FORM` | ثابت |
| `ونستروكتوريد_ينفيرينك_كونستانتس_يليمينت_نوع_باراجراف_IN_IMAGE` | `unstructured_inference.constants.ElementType.PARAGRAPH_IN_IMAGE` | ثابت |
| `ونستروكتوريد_ينفيرينك_كونستانتس_يليمينت_نوع_باراجراف_IN_TABLE` | `unstructured_inference.constants.ElementType.PARAGRAPH_IN_TABLE` | ثابت |
| `ونستروكتوريد_ينفيرينك_كونستانتس_يليمينت_نوع_بيكتور` | `unstructured_inference.constants.ElementType.PICTURE` | ثابت |
| `ونستروكتوريد_ينفيرينك_كونستانتس_يليمينت_نوع_سيكتيون_هيدير` | `unstructured_inference.constants.ElementType.SECTION_HEADER` | ثابت |
| `ونستروكتوريد_ينفيرينك_كونستانتس_يليمينت_نوع_فوتنوت` | `unstructured_inference.constants.ElementType.FOOTNOTE` | ثابت |
| `ونستروكتوريد_ينفيرينك_كونستانتس_يليمينت_نوع_فورمولا` | `unstructured_inference.constants.ElementType.FORMULA` | ثابت |
| `ونستروكتوريد_ينفيرينك_كونستانتس_يليمينت_نوع_فيجور` | `unstructured_inference.constants.ElementType.FIGURE` | ثابت |
| `ونستروكتوريد_ينفيرينك_كونستانتس_يليمينت_نوع_كابتيون` | `unstructured_inference.constants.ElementType.CAPTION` | ثابت |
| `ونستروكتوريد_ينفيرينك_كونستانتس_يليمينت_نوع_ونكاتيجوريزيد_TEXT` | `unstructured_inference.constants.ElementType.UNCATEGORIZED_TEXT` | ثابت |
| `ونستروكتوريد_ينفيرينك_ماث_FLOAT_يبسيلون` | `unstructured_inference.math.FLOAT_EPSILON` | ثابت |
| `ونستروكتوريد_ينفيرينك_موديلس_أساس_افتراضي_MODEL` | `unstructured_inference.models.base.DEFAULT_MODEL` | ثابت |
| `ونستروكتوريد_ينفيرينك_موديلس_تابليس_افتراضي_MODEL` | `unstructured_inference.models.tables.DEFAULT_MODEL` | ثابت |
| `ونستروكتوريد_ينفيرينك_موديلس_ديتيكترون_2_ونكس_هوجينجفاك_HUB_CACHE` | `unstructured_inference.models.detectron2onnx.HUGGINGFACE_HUB_CACHE` | ثابت |
| `ونستروكتوريد_ينفيرينك_ينفيرينك_بدف_يماج_PDF_بوينتس_PER_INCH` | `unstructured_inference.inference.pdf_image.PDF_POINTS_PER_INCH` | ثابت |
| `ونستروكتوريد_ينفيرينك_ينفيرينك_لياوتيليمينت_يبسيلون_AREA` | `unstructured_inference.inference.layoutelement.EPSILON_AREA` | ثابت |
