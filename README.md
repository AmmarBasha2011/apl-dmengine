Last updated: 2026-12-08

# مكتبة dmengine للغة APL

مكتبة dmengine للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `dmengine`.

## التثبيت

```
عمار مكتبة تحميل dmengine
```

أو من داخل مشروعك:

```apl
استورد dmengine
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `dmengine`، فلازم تكون متسطبة:

```
pip install dmengine
```

## الكلمات اللي بتضيفها

**225 عنصراً عربياً** (الدوال: 220، الثوابت: 5).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `دمينجين_أنواع_ستار_ينستانسيس` | `dmengine.types.StarInstances` | دالة |
| `دمينجين_أنواع_فلو_قائمة` | `dmengine.types.FlowList` | دالة |
| `دمينجين_أنواع_قائمة` | `dmengine.types.List` | دالة |
| `دمينجين_أنواع_قائمة_انسخ` | `dmengine.types.List.copy` | دالة |
| `دمينجين_أنواع_ينستانسيس` | `dmengine.types.Instances` | دالة |
| `دمينجين_اناليسيس_اناليسيس` | `dmengine.analysis.Analysis` | دالة |
| `دمينجين_اناليسيس_اناليسيس_ساف` | `dmengine.analysis.Analysis.save` | دالة |
| `دمينجين_اناليسيس_اناليسيس_كالكولات` | `dmengine.analysis.Analysis.calculate` | دالة |
| `دمينجين_اناليسيس_رأس` | `dmengine.analysis.Head` | دالة |
| `دمينجين_اناليسيس_سلوت` | `dmengine.analysis.Slot` | دالة |
| `دمينجين_اناليسيس_سلوت_قائمة` | `dmengine.analysis.SlotList` | دالة |
| `دمينجين_اناليسيس_سلوت_قائمة_فروم_هيدس` | `dmengine.analysis.SlotList.from_heads` | دالة |
| `دمينجين_اوتكونتيكستس_ثيس_فيتوريس` | `dmengine.outcontexts.ThisFeatures` | دالة |
| `دمينجين_اوتكونتيكستس_ثيس_فيتوريس_طابق` | `dmengine.outcontexts.ThisFeatures.match` | دالة |
| `دمينجين_اوتكونتيكستس_ثيس_يكسبونينت` | `dmengine.outcontexts.ThisExponent` | دالة |
| `دمينجين_اوتكونتيكستس_ثيس_يكسبونينت_طابق` | `dmengine.outcontexts.ThisExponent.match` | دالة |
| `دمينجين_اوتكونتيكستس_في_كونتيكست` | `dmengine.outcontexts.ViContext` | دالة |
| `دمينجين_اوتكونتيكستس_في_كونتيكست_طابق` | `dmengine.outcontexts.ViContext.match` | دالة |
| `دمينجين_اوتكونتيكستس_في_كونتيكستس` | `dmengine.outcontexts.ViContexts` | دالة |
| `دمينجين_اوتكونتيكستس_في_كونتيكستس_عناصر` | `dmengine.outcontexts.ViContexts.items` | دالة |
| `دمينجين_اوتكونتيكستس_في_كونتيكستس_يتيريتيمس` | `dmengine.outcontexts.ViContexts.iteritems` | دالة |
| `دمينجين_اوتكونتيكستس_فيتوريس_كونتيكست` | `dmengine.outcontexts.FeaturesContext` | دالة |
| `دمينجين_اوتكونتيكستس_وثير_فيتوريس` | `dmengine.outcontexts.OtherFeatures` | دالة |
| `دمينجين_اوتكونتيكستس_وثير_فيتوريس_طابق` | `dmengine.outcontexts.OtherFeatures.match` | دالة |
| `دمينجين_اوتكونتيكستس_وثير_يكسبونينت` | `dmengine.outcontexts.OtherExponent` | دالة |
| `دمينجين_اوتكونتيكستس_وثير_يكسبونينت_طابق` | `dmengine.outcontexts.OtherExponent.match` | دالة |
| `دمينجين_اوتكونتيكستس_يسار_فيتوريس` | `dmengine.outcontexts.LeftFeatures` | دالة |
| `دمينجين_اوتكونتيكستس_يسار_فيتوريس_طابق` | `dmengine.outcontexts.LeftFeatures.match` | دالة |
| `دمينجين_اوتكونتيكستس_يسار_يكسبونينت` | `dmengine.outcontexts.LeftExponent` | دالة |
| `دمينجين_اوتكونتيكستس_يسار_يكسبونينت_طابق` | `dmengine.outcontexts.LeftExponent.match` | دالة |
| `دمينجين_اوتكونتيكستس_يكسبونينت_كونتيكست` | `dmengine.outcontexts.ExponentContext` | دالة |
| `دمينجين_اوتكونتيكستس_يمين_فيتوريس` | `dmengine.outcontexts.RightFeatures` | دالة |
| `دمينجين_اوتكونتيكستس_يمين_فيتوريس_طابق` | `dmengine.outcontexts.RightFeatures.match` | دالة |
| `دمينجين_اوتكونتيكستس_يمين_يكسبونينت` | `dmengine.outcontexts.RightExponent` | دالة |
| `دمينجين_اوتكونتيكستس_يمين_يكسبونينت_طابق` | `dmengine.outcontexts.RightExponent.match` | دالة |
| `دمينجين_تولس_ديريف_فيلينام` | `dmengine.tools.derive_filename` | دالة |
| `دمينجين_تولس_كور_بريد_سوك` | `dmengine.tools.curr_pred_succ` | دالة |
| `دمينجين_تولس_كور_وثير` | `dmengine.tools.curr_other` | دالة |
| `دمينجين_تولس_ونيكويد` | `dmengine.tools.uniqued` | دالة |
| `دمينجين_روليس_أضف_فيتوريس` | `dmengine.rules.AddFeatures` | دالة |
| `دمينجين_روليس_انسخ_رأس` | `dmengine.rules.CopyHead` | دالة |
| `دمينجين_روليس_رول` | `dmengine.rules.Rule` | دالة |
| `دمينجين_روليس_رول_تو_كانديداتيس` | `dmengine.rules.Rule.two_candidates` | دالة |
| `دمينجين_روليس_رول_كل_كونتيكستس_طابق` | `dmengine.rules.Rule.all_contexts_match` | دالة |
| `دمينجين_روليس_رول_لوب_هيدس` | `dmengine.rules.Rule.loop_heads` | دالة |
| `دمينجين_روليس_روليس` | `dmengine.rules.Rules` | دالة |
| `دمينجين_روليس_فوسيون` | `dmengine.rules.Fusion` | دالة |
| `دمينجين_روليس_فيسيون` | `dmengine.rules.Fission` | دالة |
| `دمينجين_روليس_ميتاثيسيس` | `dmengine.rules.Metathesis` | دالة |
| `دمينجين_روليس_وبليتيراتيون` | `dmengine.rules.Obliteration` | دالة |
| `دمينجين_روليس_يمبوفيريشمينت` | `dmengine.rules.Impoverishment` | دالة |
| `دمينجين_ريبورتينج_باراديجمس_بارا_لوجس` | `dmengine.reporting.paradigms.para_logs` | دالة |
| `دمينجين_ريبورتينج_باراديجمس_باراديجمس` | `dmengine.reporting.paradigms.paradigms` | دالة |
| `دمينجين_ريبورتينج_باراديجمس_ترانس_باراديجم` | `dmengine.reporting.paradigms.trans_paradigm` | دالة |
| `دمينجين_ريبورتينج_باراديجمس_ترانس_ينب` | `dmengine.reporting.paradigms.trans_inp` | دالة |
| `دمينجين_ريبورتينج_باراديجمس_فولديد_باراديجم` | `dmengine.reporting.paradigms.folded_paradigm` | دالة |
| `دمينجين_ريبورتينج_باراديجمس_كولومنس` | `dmengine.reporting.paradigms.collumns` | دالة |
| `دمينجين_ريبورتينج_باراديجمس_هل_ترانسيتيف` | `dmengine.reporting.paradigms.is_transitive` | دالة |
| `دمينجين_ريبورتينج_باراديجمس_ينبوت_باراديجمس` | `dmengine.reporting.paradigms.input_paradigms` | دالة |
| `دمينجين_ريبورتينج_باراديجمس_ينبوت_باراديجمس_بروسيسيد` | `dmengine.reporting.paradigms.input_paradigms_processed` | دالة |
| `دمينجين_ريبورتينج_باراديجمس_ينترانس_باراديجم` | `dmengine.reporting.paradigms.intrans_paradigm` | دالة |
| `دمينجين_ريبورتينج_باكيند_ابلي` | `dmengine.reporting.backend.apply` | دالة |
| `دمينجين_ريبورتينج_باكيند_بدفلاتيكس_كومبيل` | `dmengine.reporting.backend.pdflatex_compile` | دالة |
| `دمينجين_ريبورتينج_باكيند_تيكسيفي_كومبيل` | `dmengine.reporting.backend.texify_compile` | دالة |
| `دمينجين_ريبورتينج_باكيند_عرض_داروين` | `dmengine.reporting.backend.view_darwin` | دالة |
| `دمينجين_ريبورتينج_باكيند_عرض_لينوكس` | `dmengine.reporting.backend.view_linux` | دالة |
| `دمينجين_ريبورتينج_باكيند_عرض_نوافذ` | `dmengine.reporting.backend.view_windows` | دالة |
| `دمينجين_ريبورتينج_باكيند_لاتيكسمك_كومبيل` | `dmengine.reporting.backend.latexmk_compile` | دالة |
| `دمينجين_ريبورتينج_باكيند_نو_عرض` | `dmengine.reporting.backend.no_view` | دالة |
| `دمينجين_ريبورتينج_باكيند_نو_كومبيل` | `dmengine.reporting.backend.no_compile` | دالة |
| `دمينجين_ريبورتينج_تولس_تشدير` | `dmengine.reporting.tools.chdir` | دالة |
| `دمينجين_ريبورتينج_تولس_جراوبير` | `dmengine.reporting.tools.grouper` | دالة |
| `دمينجين_ريبورتينج_تولس_سوابيكست` | `dmengine.reporting.tools.swapext` | دالة |
| `دمينجين_ريبورتينج_تولس_كورينت_مسار` | `dmengine.reporting.tools.current_path` | دالة |
| `دمينجين_ريبورتينج_تيكسيفي` | `dmengine.reporting.texify` | دالة |
| `دمينجين_ريبورتينج_روليس_أضف` | `dmengine.reporting.rules.add` | دالة |
| `دمينجين_ريبورتينج_روليس_انسخ` | `dmengine.reporting.rules.copy` | دالة |
| `دمينجين_ريبورتينج_روليس_ريجيستير` | `dmengine.reporting.rules.register` | دالة |
| `دمينجين_ريبورتينج_روليس_ريندير_روليس` | `dmengine.reporting.rules.render_rules` | دالة |
| `دمينجين_ريبورتينج_روليس_فوسيون` | `dmengine.reporting.rules.fusion` | دالة |
| `دمينجين_ريبورتينج_روليس_فيسيون` | `dmengine.reporting.rules.fission` | دالة |
| `دمينجين_ريبورتينج_روليس_ميتاثيسيس` | `dmengine.reporting.rules.metathesis` | دالة |
| `دمينجين_ريبورتينج_روليس_وبليتيراتيون` | `dmengine.reporting.rules.obliteration` | دالة |
| `دمينجين_ريبورتينج_روليس_يمبوفيريشمينت` | `dmengine.reporting.rules.impoverishment` | دالة |
| `دمينجين_ريبورتينج_ريبورت_ريبورت` | `dmengine.reporting.report.Report` | دالة |
| `دمينجين_ريبورتينج_ريبورت_ريبورت_ريندير` | `dmengine.reporting.report.Report.render` | دالة |
| `دمينجين_ريبورتينج_ريبورت_ريبورت_ساف` | `dmengine.reporting.report.Report.save` | دالة |
| `دمينجين_ريبورتينج_ريدجوستمينتس_احذف` | `dmengine.reporting.readjustments.delete` | دالة |
| `دمينجين_ريبورتينج_ريدجوستمينتس_انسخ` | `dmengine.reporting.readjustments.copy` | دالة |
| `دمينجين_ريبورتينج_ريدجوستمينتس_ترانسفورم` | `dmengine.reporting.readjustments.transform` | دالة |
| `دمينجين_ريبورتينج_ريدجوستمينتس_ريجيستير` | `dmengine.reporting.readjustments.register` | دالة |
| `دمينجين_ريبورتينج_ريدجوستمينتس_ريندير_ريدجوستمينتس` | `dmengine.reporting.readjustments.render_readjustments` | دالة |
| `دمينجين_ريبورتينج_ريدجوستمينتس_ميتاثيسيس` | `dmengine.reporting.readjustments.metathesis` | دالة |
| `دمينجين_ريبورتينج_سجل_أسطر` | `dmengine.reporting.log.lines` | دالة |
| `دمينجين_ريبورتينج_سجل_ريندير_سجل` | `dmengine.reporting.log.render_log` | دالة |
| `دمينجين_ريبورتينج_سجل_فيليست` | `dmengine.reporting.log.vilist` | دالة |
| `دمينجين_ريبورتينج_سجل_يكسبليست` | `dmengine.reporting.log.explist` | دالة |
| `دمينجين_ريبورتينج_سجل_ينسيرتليست` | `dmengine.reporting.log.insertlist` | دالة |
| `دمينجين_ريبورتينج_فيتوريس_إعداد_رو` | `dmengine.reporting.features.config_row` | دالة |
| `دمينجين_ريبورتينج_فيتوريس_ريندير_رقم` | `dmengine.reporting.features.render_number` | دالة |
| `دمينجين_ريبورتينج_فيتوريس_ريندير_فيتور` | `dmengine.reporting.features.render_feature` | دالة |
| `دمينجين_ريبورتينج_فيتوريس_ريندير_فيتوريس` | `dmengine.reporting.features.render_features` | دالة |
| `دمينجين_ريبورتينج_فيتوريس_ريندير_فيتوريكونفيج` | `dmengine.reporting.features.render_featureconfig` | دالة |
| `دمينجين_ريبورتينج_فيس_ريندير_في` | `dmengine.reporting.vis.render_vi` | دالة |
| `دمينجين_ريبورتينج_فيس_ريندير_فيس` | `dmengine.reporting.vis.render_vis` | دالة |
| `دمينجين_ريبورتينج_فيس_ريندير_يكسبونينت` | `dmengine.reporting.vis.render_exponent` | دالة |
| `دمينجين_ريبورتينج_كومون_تابولار` | `dmengine.reporting.common.tabular` | دالة |
| `دمينجين_ريبورتينج_كومون_ترانسلات` | `dmengine.reporting.common.translate` | دالة |
| `دمينجين_ريبورتينج_كونتيكستس_ريندير_كونتيكستس` | `dmengine.reporting.contexts.render_contexts` | دالة |
| `دمينجين_ريبورتينج_كونتيكستس_ريندير_يكسبكونتيكستس` | `dmengine.reporting.contexts.render_expcontexts` | دالة |
| `دمينجين_ريبورتينج_يكسامبليس_جلب_أسطر` | `dmengine.reporting.examples.get_lines` | دالة |
| `دمينجين_ريبورتينج_يكسامبليس_جلب_لابيل` | `dmengine.reporting.examples.get_label` | دالة |
| `دمينجين_ريبورتينج_يكسامبليس_ريندير_يكسامبل` | `dmengine.reporting.examples.render_example` | دالة |
| `دمينجين_ريبورتينج_ينبوتس_ريندير_رأس` | `dmengine.reporting.inputs.render_head` | دالة |
| `دمينجين_ريبورتينج_ينبوتس_ريندير_سلوت` | `dmengine.reporting.inputs.render_slot` | دالة |
| `دمينجين_ريبورتينج_ينبوتس_ريندير_سلوتليست` | `dmengine.reporting.inputs.render_slotlist` | دالة |
| `دمينجين_ريدجوستمينتس_احذف_يكسبونينت` | `dmengine.readjustments.DeleteExponent` | دالة |
| `دمينجين_ريدجوستمينتس_انسخ_يكسبونينت` | `dmengine.readjustments.CopyExponent` | دالة |
| `دمينجين_ريدجوستمينتس_ترانسفورم_يكسبونينت` | `dmengine.readjustments.TransformExponent` | دالة |
| `دمينجين_ريدجوستمينتس_ريدجوستمينت` | `dmengine.readjustments.Readjustment` | دالة |
| `دمينجين_ريدجوستمينتس_ريدجوستمينت_كل_كونتيكستس_اند_يكسب_طابق` | `dmengine.readjustments.Readjustment.all_contexts_and_exp_match` | دالة |
| `دمينجين_ريدجوستمينتس_ريدجوستمينت_كل_كونتيكستس_طابق` | `dmengine.readjustments.Readjustment.all_contexts_match` | دالة |
| `دمينجين_ريدجوستمينتس_ريدجوستمينتس` | `dmengine.readjustments.Readjustments` | دالة |
| `دمينجين_ريدجوستمينتس_ميتاثيس_يكسبونينتس` | `dmengine.readjustments.MetatheseExponents` | دالة |
| `دمينجين_فيتوريس_فيتور` | `dmengine.features.Feature` | دالة |
| `دمينجين_فيتوريس_فيتور_باج` | `dmengine.features.FeatureBag` | دالة |
| `دمينجين_فيتوريس_فيتور_باج_أضف` | `dmengine.features.FeatureBag.add` | دالة |
| `دمينجين_فيتوريس_فيتور_باج_احذف` | `dmengine.features.FeatureBag.remove` | دالة |
| `دمينجين_فيتوريس_فيتور_باج_استهلك` | `dmengine.features.FeatureBag.consume` | دالة |
| `دمينجين_فيتوريس_فيتور_باج_جزئية` | `dmengine.features.FeatureBag.issubset` | دالة |
| `دمينجين_فيتوريس_فيتور_باج_جزئية_فيسيبل` | `dmengine.features.FeatureBag.issubset_visible` | دالة |
| `دمينجين_فيتوريس_فيتور_باج_هاسكومون` | `dmengine.features.FeatureBag.hascommon` | دالة |
| `دمينجين_فيتوريس_فيتور_سيستيم` | `dmengine.features.FeatureSystem` | دالة |
| `دمينجين_فيتوريس_فيتور_سيستيم_إنشاء_فيتور` | `dmengine.features.FeatureSystem.create_feature` | دالة |
| `دمينجين_فيتوريس_فيتور_سيستيم_إنشاء_قيمة` | `dmengine.features.FeatureSystem.create_value` | دالة |
| `دمينجين_فيتوريس_فيتور_سيستيم_جلب_مفتاح` | `dmengine.features.FeatureSystem.get_key` | دالة |
| `دمينجين_فيتوريس_فيتور_سيستيم_ديريف_اسم` | `dmengine.features.FeatureSystem.derive_name` | دالة |
| `دمينجين_فيتوريس_فيتور_ضبط` | `dmengine.features.FeatureSet` | دالة |
| `دمينجين_فيتوريس_فيتور_ضبط_أضف` | `dmengine.features.FeatureSet.add` | دالة |
| `دمينجين_فيتوريس_فيتور_ضبط_احذف` | `dmengine.features.FeatureSet.remove` | دالة |
| `دمينجين_فيتوريس_فيتور_ضبط_استهلك` | `dmengine.features.FeatureSet.consume` | دالة |
| `دمينجين_فيتوريس_فيتور_ضبط_انسخ` | `dmengine.features.FeatureSet.copy` | دالة |
| `دمينجين_فيتوريس_فيتور_ضبط_جزئية` | `dmengine.features.FeatureSet.issubset` | دالة |
| `دمينجين_فيتوريس_فيتور_ضبط_جزئية_فيسيبل` | `dmengine.features.FeatureSet.issubset_visible` | دالة |
| `دمينجين_فيتوريس_فيتور_ضبط_فروم_فيتوريس` | `dmengine.features.FeatureSet.from_features` | دالة |
| `دمينجين_فيتوريس_فيتور_ضبط_فروم_فيتوريسيتس` | `dmengine.features.FeatureSet.from_featuresets` | دالة |
| `دمينجين_فيتوريس_فيتور_ضبط_فيسيبل` | `dmengine.features.FeatureSet.visible` | دالة |
| `دمينجين_فيتوريس_فيتور_ضبط_قيم` | `dmengine.features.FeatureSet.values` | دالة |
| `دمينجين_فيتوريس_فيتور_ضبط_قيم_فيسيبل` | `dmengine.features.FeatureSet.values_visible` | دالة |
| `دمينجين_فيتوريس_فيتور_ضبط_ميتا` | `dmengine.features.FeatureSetMeta` | دالة |
| `دمينجين_فيتوريس_فيتور_ضبط_هاسكومون` | `dmengine.features.FeatureSet.hascommon` | دالة |
| `دمينجين_فيتوريس_فيتور_ميتا` | `dmengine.features.FeatureMeta` | دالة |
| `دمينجين_فيتوريس_فيتور_هيد` | `dmengine.features.Feature.hide` | دالة |
| `دمينجين_فيس_فوكابولاري_عناصر` | `dmengine.vis.VocabularyItems` | دالة |
| `دمينجين_فيس_فوكابولاري_عناصر_صفّي` | `dmengine.vis.VocabularyItems.filter` | دالة |
| `دمينجين_فيس_فوكابولاري_عناصر_ماتشينج` | `dmengine.vis.VocabularyItems.matching` | دالة |
| `دمينجين_فيس_فوكابولاري_عناصر_ماتشينج_2` | `dmengine.vis.VocabularyItems.matching_` | دالة |
| `دمينجين_فيس_فوكابولاري_عنصر` | `dmengine.vis.VocabularyItem` | دالة |
| `دمينجين_فيس_فوكابولاري_عنصر_انسخ` | `dmengine.vis.VocabularyItem.copy` | دالة |
| `دمينجين_فيس_فوكابولاري_عنصر_سبيسيفيسيتي` | `dmengine.vis.VocabularyItem.specificity` | دالة |
| `دمينجين_فيس_فوكابولاري_عنصر_طابق` | `dmengine.vis.VocabularyItem.match` | دالة |
| `دمينجين_فيس_في_قائمة` | `dmengine.vis.ViList` | دالة |
| `دمينجين_فيس_في_قائمة_حسب_سبيسيفيكتي` | `dmengine.vis.ViList.by_specificty` | دالة |
| `دمينجين_فيس_في_قائمة_رتّب` | `dmengine.vis.ViList.sort` | دالة |
| `دمينجين_فيس_ماتشينج` | `dmengine.vis.Matching` | دالة |
| `دمينجين_فيس_ماتشينج_اس_ديكتس` | `dmengine.vis.Matching.as_dicts` | دالة |
| `دمينجين_فيس_ماتشينج_رتّب` | `dmengine.vis.Matching.sort` | دالة |
| `دمينجين_فيس_ماتشينج_سورتكي` | `dmengine.vis.Matching.sortkey` | دالة |
| `دمينجين_فيندور_وسيت_بيوسيت_ورديريد_ضبط` | `dmengine.vendor.oset.pyoset.OrderedSet` | دالة |
| `دمينجين_فيندور_وسيت_بيوسيت_ورديريد_ضبط_أضف` | `dmengine.vendor.oset.pyoset.OrderedSet.add` | دالة |
| `دمينجين_فيندور_وسيت_بيوسيت_ورديريد_ضبط_اسحب` | `dmengine.vendor.oset.pyoset.OrderedSet.pop` | دالة |
| `دمينجين_فيندور_وسيت_بيوسيت_ورديريد_ضبط_تجاهل` | `dmengine.vendor.oset.pyoset.OrderedSet.discard` | دالة |
| `دمينجين_كالكولات` | `dmengine.calculate` | دالة |
| `دمينجين_كالكولاتيون_روليس` | `dmengine.calculation.Rules` | دالة |
| `دمينجين_كالكولاتيون_ريدجوستمينتس` | `dmengine.calculation.Readjustments` | دالة |
| `دمينجين_كالكولاتيون_كالكولاتور` | `dmengine.calculation.Calculator` | دالة |
| `دمينجين_كالكولاتيون_يكسيكوتور` | `dmengine.calculation.Executor` | دالة |
| `دمينجين_كونتيكستس_آخر_أدرج` | `dmengine.contexts.LastInsert` | دالة |
| `دمينجين_كونتيكستس_آخر_أدرج_طابق` | `dmengine.contexts.LastInsert.match` | دالة |
| `دمينجين_كونتيكستس_أدرج_كونتيكست` | `dmengine.contexts.InsertContext` | دالة |
| `دمينجين_كونتيكستس_أي_أدرج` | `dmengine.contexts.AnyInsert` | دالة |
| `دمينجين_كونتيكستس_أي_أدرج_طابق` | `dmengine.contexts.AnyInsert.match` | دالة |
| `دمينجين_كونتيكستس_أي_رأس` | `dmengine.contexts.AnyHead` | دالة |
| `دمينجين_كونتيكستس_أي_رأس_طابق` | `dmengine.contexts.AnyHead.match` | دالة |
| `دمينجين_كونتيكستس_انيوهير` | `dmengine.contexts.Anywhere` | دالة |
| `دمينجين_كونتيكستس_انيوهير_طابق` | `dmengine.contexts.Anywhere.match` | دالة |
| `دمينجين_كونتيكستس_ثيس_رأس` | `dmengine.contexts.ThisHead` | دالة |
| `دمينجين_كونتيكستس_ثيس_رأس_طابق` | `dmengine.contexts.ThisHead.match` | دالة |
| `دمينجين_كونتيكستس_رأس_كونتيكست` | `dmengine.contexts.HeadContext` | دالة |
| `دمينجين_كونتيكستس_كونتيكست` | `dmengine.contexts.Context` | دالة |
| `دمينجين_كونتيكستس_كونتيكست_طابق` | `dmengine.contexts.Context.match` | دالة |
| `دمينجين_كونتيكستس_كونتيكستس` | `dmengine.contexts.Contexts` | دالة |
| `دمينجين_كونتيكستس_كونتيكستس_عناصر` | `dmengine.contexts.Contexts.items` | دالة |
| `دمينجين_كونتيكستس_كونتيكستس_يتيريتيمس` | `dmengine.contexts.Contexts.iteritems` | دالة |
| `دمينجين_كونتيكستس_وثير_رأس` | `dmengine.contexts.OtherHead` | دالة |
| `دمينجين_كونتيكستس_وثير_رأس_طابق` | `dmengine.contexts.OtherHead.match` | دالة |
| `دمينجين_كونتيكستس_يسار_رأس` | `dmengine.contexts.LeftHead` | دالة |
| `دمينجين_كونتيكستس_يسار_رأس_طابق` | `dmengine.contexts.LeftHead.match` | دالة |
| `دمينجين_كونتيكستس_يمين_رأس` | `dmengine.contexts.RightHead` | دالة |
| `دمينجين_كونتيكستس_يمين_رأس_طابق` | `dmengine.contexts.RightHead.match` | دالة |
| `دمينجين_ميتا_سيرياليزابل` | `dmengine.meta.serializable` | دالة |
| `دمينجين_ميتا_سيرياليزيس` | `dmengine.meta.serializes` | دالة |
| `دمينجين_ميتا_فاكتوري_ميتا` | `dmengine.meta.FactoryMeta` | دالة |
| `دمينجين_ميتا_وديكت_ريبريسينتير` | `dmengine.meta.odict_representer` | دالة |
| `دمينجين_ميتا_يمبتي_سلوتس_ميتا` | `dmengine.meta.EmptySlotsMeta` | دالة |
| `دمينجين_يكسبونينتس_بريفيكس` | `dmengine.exponents.Prefix` | دالة |
| `دمينجين_يكسبونينتس_ستيم` | `dmengine.exponents.Stem` | دالة |
| `دمينجين_يكسبونينتس_سوفيكس` | `dmengine.exponents.Suffix` | دالة |
| `دمينجين_يكسبونينتس_يكسبونينت` | `dmengine.exponents.Exponent` | دالة |
| `دمينجين_يكسبونينتس_يكسبونينت_انسخ` | `dmengine.exponents.Exponent.copy` | دالة |
| `دمينجين_يكسبونينتس_يكسبونينت_قائمة` | `dmengine.exponents.ExponentList` | دالة |
| `دمينجين_يكسبونينتس_يكسبونينت_ميتا` | `dmengine.exponents.ExponentMeta` | دالة |
| `دمينجين_ينسيرتيون_سيكليك` | `dmengine.insertion.Cyclic` | دالة |
| `دمينجين_ينسيرتيون_سيكليك_أدرج_سلوت` | `dmengine.insertion.Cyclic.insert_slot` | دالة |
| `دمينجين_ينسيرتيون_سينجل` | `dmengine.insertion.Single` | دالة |
| `دمينجين_ينسيرتيون_فلات` | `dmengine.insertion.Flat` | دالة |
| `دمينجين_ينسيرتيون_فلات_أدرج_سلوت` | `dmengine.insertion.Flat.insert_slot` | دالة |
| `دمينجين_ينسيرتيون_ونك` | `dmengine.insertion.Once` | دالة |
| `دمينجين_ينسيرتيون_ونك_أدرج_سلوت` | `dmengine.insertion.Once.insert_slot` | دالة |
| `دمينجين_ينسيرتيون_ينسيرتيون` | `dmengine.insertion.Insertion` | دالة |
| `دمينجين_ريبورتينج_باكيند_بلاتفورم` | `dmengine.reporting.backend.PLATFORM` | ثابت |
| `دمينجين_ريبورتينج_فيس_VI` | `dmengine.reporting.vis.VI` | ثابت |
| `دمينجين_فيندور_وسيت_بيوسيت_KEY` | `dmengine.vendor.oset.pyoset.KEY` | ثابت |
| `دمينجين_فيندور_وسيت_بيوسيت_NEXT` | `dmengine.vendor.oset.pyoset.NEXT` | ثابت |
| `دمينجين_فيندور_وسيت_بيوسيت_PREV` | `dmengine.vendor.oset.pyoset.PREV` | ثابت |
