# مكتبة kliff للغة APL

مكتبة kliff للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `kliff`.

## التثبيت

```
عمار مكتبة تحميل kliff
```

أو من داخل مشروعك:

```apl
استورد kliff
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `kliff`، فلازم تكون متسطبة:

```
pip install kliff
```

## الكلمات اللي بتضيفها

**221 عنصراً عربياً** (الدوال: 217، الثوابت: 4).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `كليف_اناليزيرس_رمس_اناليزير_خطأ` | `kliff.analyzers.rmse.AnalyzerError` | دالة |
| `كليف_اناليزيرس_رمس_ينيرجي_فورسيس_RMSE` | `kliff.analyzers.rmse.EnergyForcesRMSE` | دالة |
| `كليف_اناليزيرس_رمس_ينيرجي_فورسيس_RMSE_شغّل` | `kliff.analyzers.rmse.EnergyForcesRMSE.run` | دالة |
| `كليف_اناليزيرس_فيشير_فيشير` | `kliff.analyzers.fisher.Fisher` | دالة |
| `كليف_اناليزيرس_فيشير_فيشير_شغّل` | `kliff.analyzers.fisher.Fisher.run` | دالة |
| `كليف_باراليل_بارماب_1` | `kliff.parallel.parmap1` | دالة |
| `كليف_باراليل_بارماب_2` | `kliff.parallel.parmap2` | دالة |
| `كليف_باراليل_جلب_MPI_ورلد_حجم` | `kliff.parallel.get_MPI_world_size` | دالة |
| `كليف_باراليل_جلب_كونتيكست` | `kliff.parallel.get_context` | دالة |
| `كليف_ترانسفورمس_باراميتير_ترانسفورمس_باراميتير_ترانسفورم` | `kliff.transforms.parameter_transforms.ParameterTransform` | دالة |
| `كليف_ترانسفورمس_باراميتير_ترانسفورمس_باراميتير_ترانسفورم_ترانسفورم` | `kliff.transforms.parameter_transforms.ParameterTransform.transform` | دالة |
| `كليف_ترانسفورمس_باراميتير_ترانسفورمس_باراميتير_ترانسفورم_ينفيرس_ترانسفورم` | `kliff.transforms.parameter_transforms.ParameterTransform.inverse_transform` | دالة |
| `كليف_ترانسفورمس_باراميتير_ترانسفورمس_سجل_باراميتير_ترانسفورم` | `kliff.transforms.parameter_transforms.LogParameterTransform` | دالة |
| `كليف_ترانسفورمس_باراميتير_ترانسفورمس_سجل_باراميتير_ترانسفورم_ترانسفورم` | `kliff.transforms.parameter_transforms.LogParameterTransform.transform` | دالة |
| `كليف_ترانسفورمس_باراميتير_ترانسفورمس_سجل_باراميتير_ترانسفورم_ينفيرس_ترانسفورم` | `kliff.transforms.parameter_transforms.LogParameterTransform.inverse_transform` | دالة |
| `كليف_ترانسفورمس_بروبيرتي_ترانسفورمس_RMS_ماجنيتود_نورماليز_بروبيرتي_ترانسفورم` | `kliff.transforms.property_transforms.RMSMagnitudeNormalizePropertyTransform` | دالة |
| `كليف_ترانسفورمس_بروبيرتي_ترانسفورمس_RMS_ماجنيتود_نورماليز_بروبيرتي_ترانسفورم_ترانسفورم` | `kliff.transforms.property_transforms.RMSMagnitudeNormalizePropertyTransform.transform` | دالة |
| `كليف_ترانسفورمس_بروبيرتي_ترانسفورمس_RMS_ماجنيتود_نورماليز_بروبيرتي_ترانسفورم_ينفيرس` | `kliff.transforms.property_transforms.RMSMagnitudeNormalizePropertyTransform.inverse` | دالة |
| `كليف_ترانسفورمس_بروبيرتي_ترانسفورمس_RMS_نورماليز_بروبيرتي_ترانسفورم` | `kliff.transforms.property_transforms.RMSNormalizePropertyTransform` | دالة |
| `كليف_ترانسفورمس_بروبيرتي_ترانسفورمس_RMS_نورماليز_بروبيرتي_ترانسفورم_ترانسفورم` | `kliff.transforms.property_transforms.RMSNormalizePropertyTransform.transform` | دالة |
| `كليف_ترانسفورمس_بروبيرتي_ترانسفورمس_RMS_نورماليز_بروبيرتي_ترانسفورم_ينفيرس` | `kliff.transforms.property_transforms.RMSNormalizePropertyTransform.inverse` | دالة |
| `كليف_ترانسفورمس_بروبيرتي_ترانسفورمس_بروبيرتي_ترانسفورم` | `kliff.transforms.property_transforms.PropertyTransform` | دالة |
| `كليف_ترانسفورمس_بروبيرتي_ترانسفورمس_بروبيرتي_ترانسفورم_ترانسفورم` | `kliff.transforms.property_transforms.PropertyTransform.transform` | دالة |
| `كليف_ترانسفورمس_بروبيرتي_ترانسفورمس_بروبيرتي_ترانسفورم_جلب_كونفيجوراتيون_قائمة` | `kliff.transforms.property_transforms.PropertyTransform.get_configuration_list` | دالة |
| `كليف_ترانسفورمس_بروبيرتي_ترانسفورمس_بروبيرتي_ترانسفورم_خطأ` | `kliff.transforms.property_transforms.PropertyTransformError` | دالة |
| `كليف_ترانسفورمس_بروبيرتي_ترانسفورمس_بروبيرتي_ترانسفورم_ينفيرس` | `kliff.transforms.property_transforms.PropertyTransform.inverse` | دالة |
| `كليف_ترانسفورمس_بروبيرتي_ترانسفورمس_نورماليزيد_بروبيرتي_ترانسفورم` | `kliff.transforms.property_transforms.NormalizedPropertyTransform` | دالة |
| `كليف_ترانسفورمس_بروبيرتي_ترانسفورمس_نورماليزيد_بروبيرتي_ترانسفورم_ترانسفورم` | `kliff.transforms.property_transforms.NormalizedPropertyTransform.transform` | دالة |
| `كليف_ترانسفورمس_بروبيرتي_ترانسفورمس_نورماليزيد_بروبيرتي_ترانسفورم_ينفيرس` | `kliff.transforms.property_transforms.NormalizedPropertyTransform.inverse` | دالة |
| `كليف_ترانسفورمس_كونفيجوراتيون_ترانسفورمس_افتراضي_هيبيربارامس_بيسبيكتروم_افتراضي` | `kliff.transforms.configuration_transforms.default_hyperparams.bispectrum_default` | دالة |
| `كليف_ترانسفورمس_كونفيجوراتيون_ترانسفورمس_افتراضي_هيبيربارامس_سوب_افتراضي` | `kliff.transforms.configuration_transforms.default_hyperparams.soap_default` | دالة |
| `كليف_ترانسفورمس_كونفيجوراتيون_ترانسفورمس_افتراضي_هيبيربارامس_سيميتري_فونكتيونس_ضبط_30` | `kliff.transforms.configuration_transforms.default_hyperparams.symmetry_functions_set30` | دالة |
| `كليف_ترانسفورمس_كونفيجوراتيون_ترانسفورمس_افتراضي_هيبيربارامس_سيميتري_فونكتيونس_ضبط_51` | `kliff.transforms.configuration_transforms.default_hyperparams.symmetry_functions_set51` | دالة |
| `كليف_ترانسفورمس_كونفيجوراتيون_ترانسفورمس_جرافس_جراف_مودول_جراف_بيانات` | `kliff.transforms.configuration_transforms.graphs.graph_module.GraphData` | دالة |
| `كليف_ترانسفورمس_كونفيجوراتيون_ترانسفورمس_جرافس_جينيرات_جراف_بي_G_جراف` | `kliff.transforms.configuration_transforms.graphs.generate_graph.PyGGraph` | دالة |
| `كليف_ترانسفورمس_كونفيجوراتيون_ترانسفورمس_جرافس_جينيرات_جراف_بي_G_جراف_إلى_قاموس` | `kliff.transforms.configuration_transforms.graphs.generate_graph.PyGGraph.to_dict` | دالة |
| `كليف_ترانسفورمس_كونفيجوراتيون_ترانسفورمس_جرافس_جينيرات_جراف_بي_G_جراف_فروم_قاموس` | `kliff.transforms.configuration_transforms.graphs.generate_graph.PyGGraph.from_dict` | دالة |
| `كليف_ترانسفورمس_كونفيجوراتيون_ترانسفورمس_جرافس_جينيرات_جراف_راديال_جراف` | `kliff.transforms.configuration_transforms.graphs.generate_graph.RadialGraph` | دالة |
| `كليف_ترانسفورمس_كونفيجوراتيون_ترانسفورمس_جرافس_جينيرات_جراف_راديال_جراف_إلى_بي_جراف` | `kliff.transforms.configuration_transforms.graphs.generate_graph.RadialGraph.to_py_graph` | دالة |
| `كليف_ترانسفورمس_كونفيجوراتيون_ترانسفورمس_جرافس_جينيرات_جراف_راديال_جراف_فوروارد` | `kliff.transforms.configuration_transforms.graphs.generate_graph.RadialGraph.forward` | دالة |
| `كليف_ترانسفورمس_كونفيجوراتيون_ترانسفورمس_جرافس_جينيرات_جراف_راديال_جراف_يكسبورت_كيم_موديل` | `kliff.transforms.configuration_transforms.graphs.generate_graph.RadialGraph.export_kim_model` | دالة |
| `كليف_ترانسفورمس_كونفيجوراتيون_ترانسفورمس_ديسكريبتور_ينيتياليزيرس_ينيتياليز_بيسبيكتروم_فونكتيونس` | `kliff.transforms.configuration_transforms.descriptor_initializers.initialize_bispectrum_functions` | دالة |
| `كليف_ترانسفورمس_كونفيجوراتيون_ترانسفورمس_ديسكريبتور_ينيتياليزيرس_ينيتياليز_سيميتري_فونكتيونس` | `kliff.transforms.configuration_transforms.descriptor_initializers.initialize_symmetry_functions` | دالة |
| `كليف_ترانسفورمس_كونفيجوراتيون_ترانسفورمس_ديسكريبتورس_افيلابل_ديسكريبتورس` | `kliff.transforms.configuration_transforms.descriptors.AvailableDescriptors` | دالة |
| `كليف_ترانسفورمس_كونفيجوراتيون_ترانسفورمس_ديسكريبتورس_ديسكريبتور` | `kliff.transforms.configuration_transforms.descriptors.Descriptor` | دالة |
| `كليف_ترانسفورمس_كونفيجوراتيون_ترانسفورمس_ديسكريبتورس_ديسكريبتورس_خطأ` | `kliff.transforms.configuration_transforms.descriptors.DescriptorsError` | دالة |
| `كليف_ترانسفورمس_كونفيجوراتيون_ترانسفورمس_ديسكريبتورس_شو_افيلابل_ديسكريبتورس` | `kliff.transforms.configuration_transforms.descriptors.show_available_descriptors` | دالة |
| `كليف_ترانسفورمس_كونفيجوراتيون_ترانسفورمس_كونفيجوراتيون_ترانسفورم_كونفيجوراتيون_ترانسفورم` | `kliff.transforms.configuration_transforms.configuration_transform.ConfigurationTransform` | دالة |
| `كليف_ترانسفورمس_كونفيجوراتيون_ترانسفورمس_كونفيجوراتيون_ترانسفورم_كونفيجوراتيون_ترانسفورم_ترانسفورم` | `kliff.transforms.configuration_transforms.configuration_transform.ConfigurationTransform.transform` | دالة |
| `كليف_ترانسفورمس_كونفيجوراتيون_ترانسفورمس_كونفيجوراتيون_ترانسفورم_كونفيجوراتيون_ترانسفورم_فوروارد` | `kliff.transforms.configuration_transforms.configuration_transform.ConfigurationTransform.forward` | دالة |
| `كليف_ترانسفورمس_كونفيجوراتيون_ترانسفورمس_كونفيجوراتيون_ترانسفورم_كونفيجوراتيون_ترانسفورم_كولات_فن` | `kliff.transforms.configuration_transforms.configuration_transform.ConfigurationTransform.collate_fn` | دالة |
| `كليف_ترانسفورمس_كونفيجوراتيون_ترانسفورمس_كونفيجوراتيون_ترانسفورم_كونفيجوراتيون_ترانسفورم_يكسبورت_كيم_موديل` | `kliff.transforms.configuration_transforms.configuration_transform.ConfigurationTransform.export_kim_model` | دالة |
| `كليف_ترانسفورمس_كونفيجوراتيون_ترانسفورمس_كونفيجوراتيون_ترانسفورم_كونفيجوراتيون_ترانسفورم_ينفيرس` | `kliff.transforms.configuration_transforms.configuration_transform.ConfigurationTransform.inverse` | دالة |
| `كليف_ترانسفورمس_كونفيجوراتيون_ترانسفورمس_وتيلس_جلب_بس_حجم` | `kliff.transforms.configuration_transforms.utils.get_bs_size` | دالة |
| `كليف_ترانسفورمس_كونفيجوراتيون_ترانسفورمس_وتيلس_جلب_سوب_حجم` | `kliff.transforms.configuration_transforms.utils.get_soap_size` | دالة |
| `كليف_ترينير_أساس_ترينير_ترينير` | `kliff.trainer.base_trainer.Trainer` | دالة |
| `كليف_ترينير_أساس_ترينير_ترينير_إعداد_إلى_قاموس` | `kliff.trainer.base_trainer.Trainer.config_to_dict` | دالة |
| `كليف_ترينير_أساس_ترينير_ترينير_اكتب_ترينينج_ينف_يدن` | `kliff.trainer.base_trainer.Trainer.write_training_env_edn` | دالة |
| `كليف_ترينير_أساس_ترينير_ترينير_بارس_مانيفيست` | `kliff.trainer.base_trainer.Trainer.parse_manifest` | دالة |
| `كليف_ترينير_أساس_ترينير_ترينير_ترين` | `kliff.trainer.base_trainer.Trainer.train` | دالة |
| `كليف_ترينير_أساس_ترينير_ترينير_ترين_ستيب` | `kliff.trainer.base_trainer.Trainer.train_step` | دالة |
| `كليف_ترينير_أساس_ترينير_ترينير_تشيكبوينت` | `kliff.trainer.base_trainer.Trainer.checkpoint` | دالة |
| `كليف_ترينير_أساس_ترينير_ترينير_جلب_ترينير_هاش` | `kliff.trainer.base_trainer.Trainer.get_trainer_hash` | دالة |
| `كليف_ترينير_أساس_ترينير_ترينير_جلب_وبتيميزير` | `kliff.trainer.base_trainer.Trainer.get_optimizer` | دالة |
| `كليف_ترينير_أساس_ترينير_ترينير_خطأ` | `kliff.trainer.base_trainer.TrainerError` | دالة |
| `كليف_ترينير_أساس_ترينير_ترينير_ساف_إعداد` | `kliff.trainer.base_trainer.Trainer.save_config` | دالة |
| `كليف_ترينير_أساس_ترينير_ترينير_ساف_كيم_موديل` | `kliff.trainer.base_trainer.Trainer.save_kim_model` | دالة |
| `كليف_ترينير_أساس_ترينير_ترينير_سجل_بير_اتوم_اوتبوتس` | `kliff.trainer.base_trainer.Trainer.log_per_atom_outputs` | دالة |
| `كليف_ترينير_أساس_ترينير_ترينير_سيتوب_باراميتير_ترانسفورمس` | `kliff.trainer.base_trainer.Trainer.setup_parameter_transforms` | دالة |
| `كليف_ترينير_أساس_ترينير_ترينير_سيتوب_داتاسيت` | `kliff.trainer.base_trainer.Trainer.setup_dataset` | دالة |
| `كليف_ترينير_أساس_ترينير_ترينير_سيتوب_داتاسيت_ترانسفورمس` | `kliff.trainer.base_trainer.Trainer.setup_dataset_transforms` | دالة |
| `كليف_ترينير_أساس_ترينير_ترينير_سيتوب_داتاسيت_قسّم` | `kliff.trainer.base_trainer.Trainer.setup_dataset_split` | دالة |
| `كليف_ترينير_أساس_ترينير_ترينير_سيتوب_موديل` | `kliff.trainer.base_trainer.Trainer.setup_model` | دالة |
| `كليف_ترينير_أساس_ترينير_ترينير_سيتوب_وبتيميزير` | `kliff.trainer.base_trainer.Trainer.setup_optimizer` | دالة |
| `كليف_ترينير_أساس_ترينير_ترينير_سيتوب_وركسباك` | `kliff.trainer.base_trainer.Trainer.setup_workspace` | دالة |
| `كليف_ترينير_أساس_ترينير_ترينير_سيد_كل` | `kliff.trainer.base_trainer.Trainer.seed_all` | دالة |
| `كليف_ترينير_أساس_ترينير_ترينير_فاليداتيون_ستيب` | `kliff.trainer.base_trainer.Trainer.validation_step` | دالة |
| `كليف_ترينير_أساس_ترينير_ترينير_فروم_ملف` | `kliff.trainer.base_trainer.Trainer.from_file` | دالة |
| `كليف_ترينير_أساس_ترينير_ترينير_لوس` | `kliff.trainer.base_trainer.Trainer.loss` | دالة |
| `كليف_ترينير_أساس_ترينير_ترينير_ينيتياليز` | `kliff.trainer.base_trainer.Trainer.initialize` | دالة |
| `كليف_ترينير_وتيلس_لوسيس_MAE_لوس` | `kliff.trainer.utils.losses.MAE_loss` | دالة |
| `كليف_ترينير_وتيلس_لوسيس_MSE_لوس` | `kliff.trainer.utils.losses.MSE_loss` | دالة |
| `كليف_ترينير_وتيلس_ليغتنينج_وتيلس_ساف_بير_اتوم_بريديكتيونس` | `kliff.trainer.utils.lightning_utils.SavePerAtomPredictions` | دالة |
| `كليف_ترينير_وتيلس_ليغتنينج_وتيلس_ساف_بير_اتوم_بريديكتيونس_عند_ترين_باتش_نهاية` | `kliff.trainer.utils.lightning_utils.SavePerAtomPredictions.on_train_batch_end` | دالة |
| `كليف_ترينير_وتيلس_ليغتنينج_وتيلس_ساف_بير_اتوم_بريديكتيونس_عند_فاليداتيون_باتش_نهاية` | `kliff.trainer.utils.lightning_utils.SavePerAtomPredictions.on_validation_batch_end` | دالة |
| `كليف_ترينير_وتيلس_ليغتنينج_وتيلس_ساف_موديل_رد_نداء` | `kliff.trainer.utils.lightning_utils.SaveModelCallback` | دالة |
| `كليف_ترينير_وتيلس_ليغتنينج_وتيلس_ساف_موديل_رد_نداء_عند_فاليداتيون_يبوتش_نهاية` | `kliff.trainer.utils.lightning_utils.SaveModelCallback.on_validation_epoch_end` | دالة |
| `كليف_خطأ_ريبورت_يمبورت_خطأ` | `kliff.error.report_import_error` | دالة |
| `كليف_خطأ_مفتاح_نوت_فاوند_خطأ` | `kliff.error.KeyNotFoundError` | دالة |
| `كليف_خطأ_ينبوت_خطأ` | `kliff.error.InputError` | دالة |
| `كليف_داتاسيت_داتاسيت_تورتش_فينجيربرينتس_داتاسيت` | `kliff.dataset.dataset_torch.FingerprintsDataset` | دالة |
| `كليف_داتاسيت_داتاسيت_تورتش_فينجيربرينتس_كولات_فن` | `kliff.dataset.dataset_torch.fingerprints_collate_fn` | دالة |
| `كليف_داتاسيت_داتاسيت_داتاسيت` | `kliff.dataset.dataset.Dataset` | دالة |
| `كليف_داتاسيت_داتاسيت_داتاسيت_أضف_فروم_اس` | `kliff.dataset.dataset.Dataset.add_from_ase` | دالة |
| `كليف_داتاسيت_داتاسيت_داتاسيت_أضف_فروم_كولابفيت` | `kliff.dataset.dataset.Dataset.add_from_colabfit` | دالة |
| `كليف_داتاسيت_داتاسيت_داتاسيت_أضف_فروم_مسار` | `kliff.dataset.dataset.Dataset.add_from_path` | دالة |
| `كليف_داتاسيت_داتاسيت_داتاسيت_أضف_ميتاداتا` | `kliff.dataset.dataset.Dataset.add_metadata` | دالة |
| `كليف_داتاسيت_داتاسيت_داتاسيت_أضف_ويغتس` | `kliff.dataset.dataset.Dataset.add_weights` | دالة |
| `كليف_داتاسيت_داتاسيت_داتاسيت_تشيك_بروبيرتيس_كونسيستينسي` | `kliff.dataset.dataset.Dataset.check_properties_consistency` | دالة |
| `كليف_داتاسيت_داتاسيت_داتاسيت_جلب_داتاسيت_فروم_مانيفيست` | `kliff.dataset.dataset.Dataset.get_dataset_from_manifest` | دالة |
| `كليف_داتاسيت_داتاسيت_داتاسيت_جلب_كونفيجس` | `kliff.dataset.dataset.Dataset.get_configs` | دالة |
| `كليف_داتاسيت_داتاسيت_داتاسيت_جلب_مانيفيست_تشيكسوم` | `kliff.dataset.dataset.Dataset.get_manifest_checksum` | دالة |
| `كليف_داتاسيت_داتاسيت_داتاسيت_جلب_ميتاداتا` | `kliff.dataset.dataset.Dataset.get_metadata` | دالة |
| `كليف_داتاسيت_داتاسيت_داتاسيت_خطأ` | `kliff.dataset.dataset.DatasetError` | دالة |
| `كليف_داتاسيت_داتاسيت_داتاسيت_ساف_ويغتس` | `kliff.dataset.dataset.Dataset.save_weights` | دالة |
| `كليف_داتاسيت_داتاسيت_داتاسيت_فروم_اس` | `kliff.dataset.dataset.Dataset.from_ase` | دالة |
| `كليف_داتاسيت_داتاسيت_داتاسيت_فروم_كولابفيت` | `kliff.dataset.dataset.Dataset.from_colabfit` | دالة |
| `كليف_داتاسيت_داتاسيت_داتاسيت_فروم_مسار` | `kliff.dataset.dataset.Dataset.from_path` | دالة |
| `كليف_داتاسيت_داتاسيت_كونفيجوراتيون` | `kliff.dataset.dataset.Configuration` | دالة |
| `كليف_داتاسيت_داتاسيت_كونفيجوراتيون_إلى_اس_اتومس` | `kliff.dataset.dataset.Configuration.to_ase_atoms` | دالة |
| `كليف_داتاسيت_داتاسيت_كونفيجوراتيون_إلى_ملف` | `kliff.dataset.dataset.Configuration.to_file` | دالة |
| `كليف_داتاسيت_داتاسيت_كونفيجوراتيون_جلب_فولوم` | `kliff.dataset.dataset.Configuration.get_volume` | دالة |
| `كليف_داتاسيت_داتاسيت_كونفيجوراتيون_جلب_نوم_اتومس` | `kliff.dataset.dataset.Configuration.get_num_atoms` | دالة |
| `كليف_داتاسيت_داتاسيت_كونفيجوراتيون_جلب_نوم_اتومس_حسب_سبيسيس` | `kliff.dataset.dataset.Configuration.get_num_atoms_by_species` | دالة |
| `كليف_داتاسيت_داتاسيت_كونفيجوراتيون_خطأ` | `kliff.dataset.dataset.ConfigurationError` | دالة |
| `كليف_داتاسيت_داتاسيت_كونفيجوراتيون_عدد_اتومس_حسب_سبيسيس` | `kliff.dataset.dataset.Configuration.count_atoms_by_species` | دالة |
| `كليف_داتاسيت_داتاسيت_كونفيجوراتيون_فروم_اس_اتومس` | `kliff.dataset.dataset.Configuration.from_ase_atoms` | دالة |
| `كليف_داتاسيت_داتاسيت_كونفيجوراتيون_فروم_كولابفيت` | `kliff.dataset.dataset.Configuration.from_colabfit` | دالة |
| `كليف_داتاسيت_داتاسيت_كونفيجوراتيون_فروم_ملف` | `kliff.dataset.dataset.Configuration.from_file` | دالة |
| `كليف_داتاسيت_داتاسيت_كونفيجوراتيون_وردير_حسب_سبيسيس` | `kliff.dataset.dataset.Configuration.order_by_species` | دالة |
| `كليف_داتاسيت_ويغت_ماجنيتود_ينفيرس_ويغت` | `kliff.dataset.weight.MagnitudeInverseWeight` | دالة |
| `كليف_داتاسيت_ويغت_ماجنيتود_ينفيرس_ويغت_كومبوت_ويغت` | `kliff.dataset.weight.MagnitudeInverseWeight.compute_weight` | دالة |
| `كليف_داتاسيت_ويغت_ويغت` | `kliff.dataset.weight.Weight` | دالة |
| `كليف_داتاسيت_ويغت_ويغت_إلى_قاموس` | `kliff.dataset.weight.Weight.to_dict` | دالة |
| `كليف_داتاسيت_ويغت_ويغت_خطأ` | `kliff.dataset.weight.WeightError` | دالة |
| `كليف_داتاسيت_ويغت_ويغت_كومبوت_ويغت` | `kliff.dataset.weight.Weight.compute_weight` | دالة |
| `كليف_داتاسيت_يكستكسيز_اقرأ_يكستكسيز` | `kliff.dataset.extxyz.read_extxyz` | دالة |
| `كليف_داتاسيت_يكستكسيز_اكتب_يكستكسيز` | `kliff.dataset.extxyz.write_extxyz` | دالة |
| `كليف_سجل_جلب_سجل_ليفيل` | `kliff.log.get_log_level` | دالة |
| `كليف_سجل_ضبط_لوجير` | `kliff.log.set_logger` | دالة |
| `كليف_كمدلين_داتاسيت_تري` | `kliff.cmdline.dataset.Tree` | دالة |
| `كليف_كمدلين_داتاسيت_تري_سوماري` | `kliff.cmdline.dataset.Tree.summary` | دالة |
| `كليف_كمدلين_داتاسيت_تري_عدد` | `kliff.cmdline.dataset.Tree.count` | دالة |
| `كليف_كمدلين_داتاسيت_تري_والك` | `kliff.cmdline.dataset.Tree.walk` | دالة |
| `كليف_كمدلين_داتاسيت_داتاسيت_عدد` | `kliff.cmdline.dataset.dataset_count` | دالة |
| `كليف_كمدلين_داتاسيت_قسّم_داتاسيت` | `kliff.cmdline.dataset.split_dataset` | دالة |
| `كليف_كمدلين_داتاسيت_كوماند` | `kliff.cmdline.dataset.Command` | دالة |
| `كليف_كمدلين_داتاسيت_كوماند_أضف_ارجومينتس` | `kliff.cmdline.dataset.Command.add_arguments` | دالة |
| `كليف_كمدلين_داتاسيت_كوماند_شغّل` | `kliff.cmdline.dataset.Command.run` | دالة |
| `كليف_كمدلين_كلي_مين` | `kliff.cmdline.cli.main` | دالة |
| `كليف_ليجاسي_ديسكريبتورس_بيسبيكتروم_بس_بيسبيكتروم` | `kliff.legacy.descriptors.bispectrum.bs.Bispectrum` | دالة |
| `كليف_ليجاسي_ديسكريبتورس_بيسبيكتروم_بس_بيسبيكتروم_ضبط_كوتوف` | `kliff.legacy.descriptors.bispectrum.bs.Bispectrum.set_cutoff` | دالة |
| `كليف_ليجاسي_ديسكريبتورس_بيسبيكتروم_بس_بيسبيكتروم_ضبط_ويغت` | `kliff.legacy.descriptors.bispectrum.bs.Bispectrum.set_weight` | دالة |
| `كليف_ليجاسي_ديسكريبتورس_بيسبيكتروم_بس_بيسبيكتروم_كومبوت_زيتا` | `kliff.legacy.descriptors.bispectrum.bs.Bispectrum.compute_zeta` | دالة |
| `كليف_ليجاسي_ديسكريبتورس_بيسبيكتروم_بس_بيسبيكتروم_كومبوت_زيتا_اند_دزيتا_در` | `kliff.legacy.descriptors.bispectrum.bs.Bispectrum.compute_zeta_and_dzeta_dr` | دالة |
| `كليف_ليجاسي_ديسكريبتورس_بيسبيكتروم_بيسبيكتروم_بيسبيكتروم` | `kliff.legacy.descriptors.bispectrum.bispectrum.Bispectrum` | دالة |
| `كليف_ليجاسي_ديسكريبتورس_بيسبيكتروم_بيسبيكتروم_بيسبيكتروم_ترانسفورم` | `kliff.legacy.descriptors.bispectrum.bispectrum.Bispectrum.transform` | دالة |
| `كليف_ليجاسي_ديسكريبتورس_بيسبيكتروم_بيسبيكتروم_بيسبيكتروم_جلب_حجم` | `kliff.legacy.descriptors.bispectrum.bispectrum.Bispectrum.get_size` | دالة |
| `كليف_ليجاسي_ديسكريبتورس_بيسبيكتروم_بيسبيكتروم_بيسبيكتروم_حدّث_هيبيربارامس` | `kliff.legacy.descriptors.bispectrum.bispectrum.Bispectrum.update_hyperparams` | دالة |
| `كليف_ليجاسي_ديسكريبتورس_بيسبيكتروم_بيسبيكتروم_بيسبيكتروم_خطأ` | `kliff.legacy.descriptors.bispectrum.bispectrum.BispectrumError` | دالة |
| `كليف_ليجاسي_ديسكريبتورس_ديسكريبتور_جينيرات_سبيسيس_كود` | `kliff.legacy.descriptors.descriptor.generate_species_code` | دالة |
| `كليف_ليجاسي_ديسكريبتورس_ديسكريبتور_جينيرات_فريد_كوتوف_أزواج` | `kliff.legacy.descriptors.descriptor.generate_unique_cutoff_pairs` | دالة |
| `كليف_ليجاسي_ديسكريبتورس_ديسكريبتور_جينيرات_فول_كوتوف` | `kliff.legacy.descriptors.descriptor.generate_full_cutoff` | دالة |
| `كليف_ليجاسي_ديسكريبتورس_ديسكريبتور_حمّل_فينجيربرينتس` | `kliff.legacy.descriptors.descriptor.load_fingerprints` | دالة |
| `كليف_ليجاسي_ديسكريبتورس_ديسكريبتور_ديسكريبتور` | `kliff.legacy.descriptors.descriptor.Descriptor` | دالة |
| `كليف_ليجاسي_ديسكريبتورس_ديسكريبتور_ديسكريبتور_اكتب_كيم_بارامس` | `kliff.legacy.descriptors.descriptor.Descriptor.write_kim_params` | دالة |
| `كليف_ليجاسي_ديسكريبتورس_ديسكريبتور_ديسكريبتور_ترانسفورم` | `kliff.legacy.descriptors.descriptor.Descriptor.transform` | دالة |
| `كليف_ليجاسي_ديسكريبتورس_ديسكريبتور_ديسكريبتور_جلب_حجم` | `kliff.legacy.descriptors.descriptor.Descriptor.get_size` | دالة |
| `كليف_ليجاسي_ديسكريبتورس_ديسكريبتور_ديسكريبتور_جلب_دتيب` | `kliff.legacy.descriptors.descriptor.Descriptor.get_dtype` | دالة |
| `كليف_ليجاسي_ديسكريبتورس_ديسكريبتور_ديسكريبتور_جلب_ستديف` | `kliff.legacy.descriptors.descriptor.Descriptor.get_stdev` | دالة |
| `كليف_ليجاسي_ديسكريبتورس_ديسكريبتور_ديسكريبتور_جلب_كوتوف` | `kliff.legacy.descriptors.descriptor.Descriptor.get_cutoff` | دالة |
| `كليف_ليجاسي_ديسكريبتورس_ديسكريبتور_ديسكريبتور_جلب_متوسط` | `kliff.legacy.descriptors.descriptor.Descriptor.get_mean` | دالة |
| `كليف_ليجاسي_ديسكريبتورس_ديسكريبتور_ديسكريبتور_جلب_هيبيربارامس` | `kliff.legacy.descriptors.descriptor.Descriptor.get_hyperparams` | دالة |
| `كليف_ليجاسي_ديسكريبتورس_ديسكريبتور_ديسكريبتور_جينيرات_فينجيربرينتس` | `kliff.legacy.descriptors.descriptor.Descriptor.generate_fingerprints` | دالة |
| `كليف_ليجاسي_ديسكريبتورس_ديسكريبتور_ديسكريبتور_حالة_قاموس` | `kliff.legacy.descriptors.descriptor.Descriptor.state_dict` | دالة |
| `كليف_ليجاسي_ديسكريبتورس_ديسكريبتور_ديسكريبتور_حمّل_حالة_قاموس` | `kliff.legacy.descriptors.descriptor.Descriptor.load_state_dict` | دالة |
| `كليف_ليجاسي_ديسكريبتورس_ديسكريبتور_ديسكريبتور_خطأ` | `kliff.legacy.descriptors.descriptor.DescriptorError` | دالة |
| `كليف_ليجاسي_ديسكريبتورس_سيميتري_فونكتيون_سف_ديسكريبتور` | `kliff.legacy.descriptors.symmetry_function.sf.Descriptor` | دالة |
| `كليف_ليجاسي_ديسكريبتورس_سيميتري_فونكتيون_سف_ديسكريبتور_أضف_ديسكريبتور` | `kliff.legacy.descriptors.symmetry_function.sf.Descriptor.add_descriptor` | دالة |
| `كليف_ليجاسي_ديسكريبتورس_سيميتري_فونكتيون_سف_ديسكريبتور_جلب_نوم_ديسكريبتورس` | `kliff.legacy.descriptors.symmetry_function.sf.Descriptor.get_num_descriptors` | دالة |
| `كليف_ليجاسي_ديسكريبتورس_سيميتري_فونكتيون_سف_ديسكريبتور_جينيرات_واحد_اتوم` | `kliff.legacy.descriptors.symmetry_function.sf.Descriptor.generate_one_atom` | دالة |
| `كليف_ليجاسي_ديسكريبتورس_سيميتري_فونكتيون_سف_ديسكريبتور_ضبط_كوتوف` | `kliff.legacy.descriptors.symmetry_function.sf.Descriptor.set_cutoff` | دالة |
| `كليف_ليجاسي_ديسكريبتورس_سيميتري_فونكتيون_سيم_فن_جلب_ضبط_30` | `kliff.legacy.descriptors.symmetry_function.sym_fn.get_set30` | دالة |
| `كليف_ليجاسي_ديسكريبتورس_سيميتري_فونكتيون_سيم_فن_جلب_ضبط_51` | `kliff.legacy.descriptors.symmetry_function.sym_fn.get_set51` | دالة |
| `كليف_ليجاسي_ديسكريبتورس_سيميتري_فونكتيون_سيم_فن_سيميتري_فونكتيون` | `kliff.legacy.descriptors.symmetry_function.sym_fn.SymmetryFunction` | دالة |
| `كليف_ليجاسي_ديسكريبتورس_سيميتري_فونكتيون_سيم_فن_سيميتري_فونكتيون_اكتب_كيم_بارامس` | `kliff.legacy.descriptors.symmetry_function.sym_fn.SymmetryFunction.write_kim_params` | دالة |
| `كليف_ليجاسي_ديسكريبتورس_سيميتري_فونكتيون_سيم_فن_سيميتري_فونكتيون_ترانسفورم` | `kliff.legacy.descriptors.symmetry_function.sym_fn.SymmetryFunction.transform` | دالة |
| `كليف_ليجاسي_ديسكريبتورس_سيميتري_فونكتيون_سيم_فن_سيميتري_فونكتيون_جلب_حجم` | `kliff.legacy.descriptors.symmetry_function.sym_fn.SymmetryFunction.get_size` | دالة |
| `كليف_ليجاسي_ديسكريبتورس_سيميتري_فونكتيون_سيم_فن_سيميتري_فونكتيون_جلب_هيبيربارامس` | `kliff.legacy.descriptors.symmetry_function.sym_fn.SymmetryFunction.get_hyperparams` | دالة |
| `كليف_ليجاسي_ديسكريبتورس_سيميتري_فونكتيون_سيم_فن_سيميتري_فونكتيون_خطأ` | `kliff.legacy.descriptors.symmetry_function.sym_fn.SymmetryFunctionError` | دالة |
| `كليف_ليجاسي_ن_دروباوت` | `kliff.legacy.nn.Dropout` | دالة |
| `كليف_ليجاسي_ن_دروباوت_فوروارد` | `kliff.legacy.nn.Dropout.forward` | دالة |
| `كليف_نيغبور_نيغبور_اسيمبل_ستريس` | `kliff.neighbor.neighbor.assemble_stress` | دالة |
| `كليف_نيغبور_نيغبور_اسيمبل_فورسيس` | `kliff.neighbor.neighbor.assemble_forces` | دالة |
| `كليف_نيغبور_نيغبور_نيغبور_قائمة` | `kliff.neighbor.neighbor.NeighborList` | دالة |
| `كليف_نيغبور_نيغبور_نيغبور_قائمة_إنشاء_نيغ` | `kliff.neighbor.neighbor.NeighborList.create_neigh` | دالة |
| `كليف_نيغبور_نيغبور_نيغبور_قائمة_جلب_بادينج_سبيسيس` | `kliff.neighbor.neighbor.NeighborList.get_padding_species` | دالة |
| `كليف_نيغبور_نيغبور_نيغبور_قائمة_جلب_بادينج_سبيسيس_كود` | `kliff.neighbor.neighbor.NeighborList.get_padding_species_code` | دالة |
| `كليف_نيغبور_نيغبور_نيغبور_قائمة_جلب_بادينج_كوردس` | `kliff.neighbor.neighbor.NeighborList.get_padding_coords` | دالة |
| `كليف_نيغبور_نيغبور_نيغبور_قائمة_جلب_بادينج_يماج` | `kliff.neighbor.neighbor.NeighborList.get_padding_image` | دالة |
| `كليف_نيغبور_نيغبور_نيغبور_قائمة_جلب_سبيسيس` | `kliff.neighbor.neighbor.NeighborList.get_species` | دالة |
| `كليف_نيغبور_نيغبور_نيغبور_قائمة_جلب_سبيسيس_كود` | `kliff.neighbor.neighbor.NeighborList.get_species_code` | دالة |
| `كليف_نيغبور_نيغبور_نيغبور_قائمة_جلب_كوردس` | `kliff.neighbor.neighbor.NeighborList.get_coords` | دالة |
| `كليف_نيغبور_نيغبور_نيغبور_قائمة_جلب_نومنيغ_اند_نيغليست_1D` | `kliff.neighbor.neighbor.NeighborList.get_numneigh_and_neighlist_1D` | دالة |
| `كليف_نيغبور_نيغبور_نيغبور_قائمة_جلب_نيغ` | `kliff.neighbor.neighbor.NeighborList.get_neigh` | دالة |
| `كليف_نيغبور_نيغبور_نيغبور_قائمة_جلب_يماج` | `kliff.neighbor.neighbor.NeighborList.get_image` | دالة |
| `كليف_نيغبور_نيغبور_نيغبور_قائمة_خطأ` | `kliff.neighbor.neighbor.NeighborListError` | دالة |
| `كليف_نيغبور_نيغليست_نيغ_قائمة` | `kliff.neighbor.neighlist.NeighList` | دالة |
| `كليف_نيغبور_نيغليست_نيغ_قائمة_بويلد` | `kliff.neighbor.neighlist.NeighList.build` | دالة |
| `كليف_نيغبور_نيغليست_نيغ_قائمة_جلب_نيغ` | `kliff.neighbor.neighlist.NeighList.get_neigh` | دالة |
| `كليف_وتيلس_إلى_مسار` | `kliff.utils.to_path` | دالة |
| `كليف_وتيلس_إنشاء_ديريكتوري` | `kliff.utils.create_directory` | دالة |
| `كليف_وتيلس_بيكل_حمّل` | `kliff.utils.pickle_load` | دالة |
| `كليف_وتيلس_بيكل_فرّغ` | `kliff.utils.pickle_dump` | دالة |
| `كليف_وتيلس_تورتش_افيلابل` | `kliff.utils.torch_available` | دالة |
| `كليف_وتيلس_تورتش_جيوميتريك_افيلابل` | `kliff.utils.torch_geometric_available` | دالة |
| `كليف_وتيلس_جلب_ن_كونفيجس_ين_كسيز` | `kliff.utils.get_n_configs_in_xyz` | دالة |
| `كليف_وتيلس_دونلود_داتاسيت` | `kliff.utils.download_dataset` | دالة |
| `كليف_وتيلس_ستريس_إلى_تينسور` | `kliff.utils.stress_to_tensor` | دالة |
| `كليف_وتيلس_ستريس_إلى_فويجت` | `kliff.utils.stress_to_voigt` | دالة |
| `كليف_وتيلس_سيد_كل` | `kliff.utils.seed_all` | دالة |
| `كليف_وتيلس_طول_يكوال` | `kliff.utils.length_equal` | دالة |
| `كليف_وتيلس_قسّم_نص` | `kliff.utils.split_string` | دالة |
| `كليف_وتيلس_هل_كيم_موديل_ينستاليد` | `kliff.utils.is_kim_model_installed` | دالة |
| `كليف_وتيلس_يامل_حمّل` | `kliff.utils.yaml_load` | دالة |
| `كليف_وتيلس_يامل_فرّغ` | `kliff.utils.yaml_dump` | دالة |
| `كليف_وتيلس_ينستال_كيم_موديل` | `kliff.utils.install_kim_model` | دالة |
| `كليف_ترانسفورمس_باراميتير_ترانسفورمس_TYPE_تشيكينج` | `kliff.transforms.parameter_transforms.TYPE_CHECKING` | ثابت |
| `كليف_ترينير_أساس_ترينير_TYPE_تشيكينج` | `kliff.trainer.base_trainer.TYPE_CHECKING` | ثابت |
| `كليف_داتاسيت_داتاسيت_TYPE_تشيكينج` | `kliff.dataset.dataset.TYPE_CHECKING` | ثابت |
| `كليف_سجل_LOG_LEVEL` | `kliff.log.LOG_LEVEL` | ثابت |
