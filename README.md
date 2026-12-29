Last updated: 2026-12-04

# مكتبة pycollada للغة APL

مكتبة collada للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `collada`.

## التثبيت

```
عمار مكتبة تحميل pycollada
```

أو من داخل مشروعك:

```apl
استورد collada
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `collada`، فلازم تكون متسطبة:

```
pip install pycollada
```

## الكلمات اللي بتضيفها

**248 عنصراً عربياً** (الدوال: 238، الثوابت: 10).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `كولادا_اسيت_UP_AXIS` | `collada.asset.UP_AXIS` | دالة |
| `كولادا_اسيت_اسيت` | `collada.asset.Asset` | دالة |
| `كولادا_اسيت_اسيت_حمّل` | `collada.asset.Asset.load` | دالة |
| `كولادا_اسيت_اسيت_ساف` | `collada.asset.Asset.save` | دالة |
| `كولادا_اسيت_كونتريبوتور` | `collada.asset.Contributor` | دالة |
| `كولادا_اسيت_كونتريبوتور_حمّل` | `collada.asset.Contributor.load` | دالة |
| `كولادا_اسيت_كونتريبوتور_ساف` | `collada.asset.Contributor.save` | دالة |
| `كولادا_انيماتيون_انيماتيون` | `collada.animation.Animation` | دالة |
| `كولادا_انيماتيون_انيماتيون_حمّل` | `collada.animation.Animation.load` | دالة |
| `كولادا_بريميتيف_باوند_بريميتيف` | `collada.primitive.BoundPrimitive` | دالة |
| `كولادا_بريميتيف_باوند_بريميتيف_شابيس` | `collada.primitive.BoundPrimitive.shapes` | دالة |
| `كولادا_بريميتيف_بريميتيف` | `collada.primitive.Primitive` | دالة |
| `كولادا_بريميتيف_بريميتيف_بيند` | `collada.primitive.Primitive.bind` | دالة |
| `كولادا_بريميتيف_بريميتيف_جلب_ينبوت_قائمة` | `collada.primitive.Primitive.getInputList` | دالة |
| `كولادا_بريميتيف_بريميتيف_ساف` | `collada.primitive.Primitive.save` | دالة |
| `كولادا_بوليجونس_باوند_بوليجونس` | `collada.polygons.BoundPolygons` | دالة |
| `كولادا_بوليجونس_بوليجونس` | `collada.polygons.Polygons` | دالة |
| `كولادا_بوليجونس_بوليجونس_بيند` | `collada.polygons.Polygons.bind` | دالة |
| `كولادا_بوليجونس_بوليجونس_حمّل` | `collada.polygons.Polygons.load` | دالة |
| `كولادا_بوليليست_باوند_بوليليست` | `collada.polylist.BoundPolylist` | دالة |
| `كولادا_بوليليست_باوند_بوليليست_بوليجونس` | `collada.polylist.BoundPolylist.polygons` | دالة |
| `كولادا_بوليليست_باوند_بوليليست_تريانجليسيت` | `collada.polylist.BoundPolylist.triangleset` | دالة |
| `كولادا_بوليليست_باوند_بوليليست_شابيس` | `collada.polylist.BoundPolylist.shapes` | دالة |
| `كولادا_بوليليست_بوليجون` | `collada.polylist.Polygon` | دالة |
| `كولادا_بوليليست_بوليجون_تريانجليس` | `collada.polylist.Polygon.triangles` | دالة |
| `كولادا_بوليليست_بوليليست` | `collada.polylist.Polylist` | دالة |
| `كولادا_بوليليست_بوليليست_بيند` | `collada.polylist.Polylist.bind` | دالة |
| `كولادا_بوليليست_بوليليست_تريانجليسيت` | `collada.polylist.Polylist.triangleset` | دالة |
| `كولادا_بوليليست_بوليليست_حمّل` | `collada.polylist.Polylist.load` | دالة |
| `كولادا_تريانجليسيت_باوند_تريانجل_ضبط` | `collada.triangleset.BoundTriangleSet` | دالة |
| `كولادا_تريانجليسيت_باوند_تريانجل_ضبط_تريانجليس` | `collada.triangleset.BoundTriangleSet.triangles` | دالة |
| `كولادا_تريانجليسيت_باوند_تريانجل_ضبط_جينيرات_نورمالس` | `collada.triangleset.BoundTriangleSet.generateNormals` | دالة |
| `كولادا_تريانجليسيت_باوند_تريانجل_ضبط_شابيس` | `collada.triangleset.BoundTriangleSet.shapes` | دالة |
| `كولادا_تريانجليسيت_تريانجل` | `collada.triangleset.Triangle` | دالة |
| `كولادا_تريانجليسيت_تريانجل_ضبط` | `collada.triangleset.TriangleSet` | دالة |
| `كولادا_تريانجليسيت_تريانجل_ضبط_بيند` | `collada.triangleset.TriangleSet.bind` | دالة |
| `كولادا_تريانجليسيت_تريانجل_ضبط_جينيرات_تيكس_تانجينتس_اند_بينورمالس` | `collada.triangleset.TriangleSet.generateTexTangentsAndBinormals` | دالة |
| `كولادا_تريانجليسيت_تريانجل_ضبط_جينيرات_نورمالس` | `collada.triangleset.TriangleSet.generateNormals` | دالة |
| `كولادا_تريانجليسيت_تريانجل_ضبط_حمّل` | `collada.triangleset.TriangleSet.load` | دالة |
| `كولادا_جيوميتري_باوند_جيوميتري` | `collada.geometry.BoundGeometry` | دالة |
| `كولادا_جيوميتري_باوند_جيوميتري_بريميتيفيس` | `collada.geometry.BoundGeometry.primitives` | دالة |
| `كولادا_جيوميتري_جيوميتري` | `collada.geometry.Geometry` | دالة |
| `كولادا_جيوميتري_جيوميتري_إنشاء_بوليجونس` | `collada.geometry.Geometry.createPolygons` | دالة |
| `كولادا_جيوميتري_جيوميتري_إنشاء_بوليليست` | `collada.geometry.Geometry.createPolylist` | دالة |
| `كولادا_جيوميتري_جيوميتري_إنشاء_تريانجل_ضبط` | `collada.geometry.Geometry.createTriangleSet` | دالة |
| `كولادا_جيوميتري_جيوميتري_إنشاء_سطر_ضبط` | `collada.geometry.Geometry.createLineSet` | دالة |
| `كولادا_جيوميتري_جيوميتري_بيند` | `collada.geometry.Geometry.bind` | دالة |
| `كولادا_جيوميتري_جيوميتري_حمّل` | `collada.geometry.Geometry.load` | دالة |
| `كولادا_جيوميتري_جيوميتري_ساف` | `collada.geometry.Geometry.save` | دالة |
| `كولادا_ريساورسيس_ريساورك_نص` | `collada.resources.resource_string` | دالة |
| `كولادا_ساورك_ID_ريف_ساورك` | `collada.source.IDRefSource` | دالة |
| `كولادا_ساورك_ID_ريف_ساورك_حمّل` | `collada.source.IDRefSource.load` | دالة |
| `كولادا_ساورك_ID_ريف_ساورك_ساف` | `collada.source.IDRefSource.save` | دالة |
| `كولادا_ساورك_اسم_ساورك` | `collada.source.NameSource` | دالة |
| `كولادا_ساورك_اسم_ساورك_حمّل` | `collada.source.NameSource.load` | دالة |
| `كولادا_ساورك_اسم_ساورك_ساف` | `collada.source.NameSource.save` | دالة |
| `كولادا_ساورك_ساورك` | `collada.source.Source` | دالة |
| `كولادا_ساورك_ساورك_حمّل` | `collada.source.Source.load` | دالة |
| `كولادا_ساورك_عشري_ساورك` | `collada.source.FloatSource` | دالة |
| `كولادا_ساورك_عشري_ساورك_حمّل` | `collada.source.FloatSource.load` | دالة |
| `كولادا_ساورك_عشري_ساورك_ساف` | `collada.source.FloatSource.save` | دالة |
| `كولادا_ساورك_ينبوت_قائمة` | `collada.source.InputList` | دالة |
| `كولادا_ساورك_ينبوت_قائمة_أضف_ينبوت` | `collada.source.InputList.addInput` | دالة |
| `كولادا_ساورك_ينبوت_قائمة_جلب_قائمة` | `collada.source.InputList.getList` | دالة |
| `كولادا_ستشيما_كولادا_ريسولفير` | `collada.schema.ColladaResolver` | دالة |
| `كولادا_ستشيما_كولادا_ريسولفير_ريسولف` | `collada.schema.ColladaResolver.resolve` | دالة |
| `كولادا_ستشيما_كولادا_فاليداتور` | `collada.schema.ColladaValidator` | دالة |
| `كولادا_ستشيما_كولادا_فاليداتور_فاليدات` | `collada.schema.ColladaValidator.validate` | دالة |
| `كولادا_سين_ترانسفورم` | `collada.scene.Transform` | دالة |
| `كولادا_سين_ترانسفورم_ساف` | `collada.scene.Transform.save` | دالة |
| `كولادا_سين_ترانسلات_ترانسفورم` | `collada.scene.TranslateTransform` | دالة |
| `كولادا_سين_ترانسلات_ترانسفورم_حمّل` | `collada.scene.TranslateTransform.load` | دالة |
| `كولادا_سين_جيوميتري_نود` | `collada.scene.GeometryNode` | دالة |
| `كولادا_سين_جيوميتري_نود_حمّل` | `collada.scene.GeometryNode.load` | دالة |
| `كولادا_سين_جيوميتري_نود_ساف` | `collada.scene.GeometryNode.save` | دالة |
| `كولادا_سين_جيوميتري_نود_وبجيكتس` | `collada.scene.GeometryNode.objects` | دالة |
| `كولادا_سين_حمّل_نود` | `collada.scene.loadNode` | دالة |
| `كولادا_سين_داي_ينستانك_نوت_لوديد_خطأ` | `collada.scene.DaeInstanceNotLoadedError` | دالة |
| `كولادا_سين_دوّر_ترانسفورم` | `collada.scene.RotateTransform` | دالة |
| `كولادا_سين_دوّر_ترانسفورم_حمّل` | `collada.scene.RotateTransform.load` | دالة |
| `كولادا_سين_سكال_ترانسفورم` | `collada.scene.ScaleTransform` | دالة |
| `كولادا_سين_سكال_ترانسفورم_حمّل` | `collada.scene.ScaleTransform.load` | دالة |
| `كولادا_سين_سين` | `collada.scene.Scene` | دالة |
| `كولادا_سين_سين_حمّل` | `collada.scene.Scene.load` | دالة |
| `كولادا_سين_سين_ساف` | `collada.scene.Scene.save` | دالة |
| `كولادا_سين_سين_نود` | `collada.scene.SceneNode` | دالة |
| `كولادا_سين_سين_نود_وبجيكتس` | `collada.scene.SceneNode.objects` | دالة |
| `كولادا_سين_سين_وبجيكتس` | `collada.scene.Scene.objects` | دالة |
| `كولادا_سين_كاميرا_نود` | `collada.scene.CameraNode` | دالة |
| `كولادا_سين_كاميرا_نود_حمّل` | `collada.scene.CameraNode.load` | دالة |
| `كولادا_سين_كاميرا_نود_ساف` | `collada.scene.CameraNode.save` | دالة |
| `كولادا_سين_كاميرا_نود_وبجيكتس` | `collada.scene.CameraNode.objects` | دالة |
| `كولادا_سين_كونترولير_نود` | `collada.scene.ControllerNode` | دالة |
| `كولادا_سين_كونترولير_نود_حمّل` | `collada.scene.ControllerNode.load` | دالة |
| `كولادا_سين_كونترولير_نود_ساف` | `collada.scene.ControllerNode.save` | دالة |
| `كولادا_سين_كونترولير_نود_وبجيكتس` | `collada.scene.ControllerNode.objects` | دالة |
| `كولادا_سين_لوك_عند_ترانسفورم` | `collada.scene.LookAtTransform` | دالة |
| `كولادا_سين_لوك_عند_ترانسفورم_حمّل` | `collada.scene.LookAtTransform.load` | دالة |
| `كولادا_سين_ليغت_نود` | `collada.scene.LightNode` | دالة |
| `كولادا_سين_ليغت_نود_حمّل` | `collada.scene.LightNode.load` | دالة |
| `كولادا_سين_ليغت_نود_ساف` | `collada.scene.LightNode.save` | دالة |
| `كولادا_سين_ليغت_نود_وبجيكتس` | `collada.scene.LightNode.objects` | دالة |
| `كولادا_سين_ماتريكس_ترانسفورم` | `collada.scene.MatrixTransform` | دالة |
| `كولادا_سين_ماتريكس_ترانسفورم_حمّل` | `collada.scene.MatrixTransform.load` | دالة |
| `كولادا_سين_ماتيريال_نود` | `collada.scene.MaterialNode` | دالة |
| `كولادا_سين_ماتيريال_نود_حمّل` | `collada.scene.MaterialNode.load` | دالة |
| `كولادا_سين_ماتيريال_نود_ساف` | `collada.scene.MaterialNode.save` | دالة |
| `كولادا_سين_ماتيريال_نود_وبجيكتس` | `collada.scene.MaterialNode.objects` | دالة |
| `كولادا_سين_ماك_روتاتيون_ماتريكس` | `collada.scene.makeRotationMatrix` | دالة |
| `كولادا_سين_نود` | `collada.scene.Node` | دالة |
| `كولادا_سين_نود_حمّل` | `collada.scene.Node.load` | دالة |
| `كولادا_سين_نود_ساف` | `collada.scene.Node.save` | دالة |
| `كولادا_سين_نود_نود` | `collada.scene.NodeNode` | دالة |
| `كولادا_سين_نود_نود_حمّل` | `collada.scene.NodeNode.load` | دالة |
| `كولادا_سين_نود_نود_ساف` | `collada.scene.NodeNode.save` | دالة |
| `كولادا_سين_نود_نود_وبجيكتس` | `collada.scene.NodeNode.objects` | دالة |
| `كولادا_سين_نود_وبجيكتس` | `collada.scene.Node.objects` | دالة |
| `كولادا_سين_يكسترا_نود` | `collada.scene.ExtraNode` | دالة |
| `كولادا_سين_يكسترا_نود_حمّل` | `collada.scene.ExtraNode.load` | دالة |
| `كولادا_سين_يكسترا_نود_ساف` | `collada.scene.ExtraNode.save` | دالة |
| `كولادا_سين_يكسترا_نود_وبجيكتس` | `collada.scene.ExtraNode.objects` | دالة |
| `كولادا_كاميرا_باوند_بيرسبيكتيف_كاميرا` | `collada.camera.BoundPerspectiveCamera` | دالة |
| `كولادا_كاميرا_باوند_كاميرا` | `collada.camera.BoundCamera` | دالة |
| `كولادا_كاميرا_باوند_ورثوجرافيك_كاميرا` | `collada.camera.BoundOrthographicCamera` | دالة |
| `كولادا_كاميرا_بيرسبيكتيف_كاميرا` | `collada.camera.PerspectiveCamera` | دالة |
| `كولادا_كاميرا_بيرسبيكتيف_كاميرا_بيند` | `collada.camera.PerspectiveCamera.bind` | دالة |
| `كولادا_كاميرا_بيرسبيكتيف_كاميرا_حمّل` | `collada.camera.PerspectiveCamera.load` | دالة |
| `كولادا_كاميرا_بيرسبيكتيف_كاميرا_ساف` | `collada.camera.PerspectiveCamera.save` | دالة |
| `كولادا_كاميرا_كاميرا` | `collada.camera.Camera` | دالة |
| `كولادا_كاميرا_كاميرا_حمّل` | `collada.camera.Camera.load` | دالة |
| `كولادا_كاميرا_ورثوجرافيك_كاميرا` | `collada.camera.OrthographicCamera` | دالة |
| `كولادا_كاميرا_ورثوجرافيك_كاميرا_بيند` | `collada.camera.OrthographicCamera.bind` | دالة |
| `كولادا_كاميرا_ورثوجرافيك_كاميرا_حمّل` | `collada.camera.OrthographicCamera.load` | دالة |
| `كولادا_كاميرا_ورثوجرافيك_كاميرا_ساف` | `collada.camera.OrthographicCamera.save` | دالة |
| `كولادا_كسملوتيل_إنشاء_يليمينت_تري` | `collada.xmlutil.createElementTree` | دالة |
| `كولادا_كسملوتيل_اكتب_XML` | `collada.xmlutil.writeXML` | دالة |
| `كولادا_كولادا` | `collada.Collada` | دالة |
| `كولادا_كولادا_اكتب` | `collada.Collada.write` | دالة |
| `كولادا_كولادا_ساف` | `collada.Collada.save` | دالة |
| `كولادا_كولادا_هاندل_خطأ` | `collada.Collada.handleError` | دالة |
| `كولادا_كولادا_يجنور_يرورس` | `collada.Collada.ignoreErrors` | دالة |
| `كولادا_كومون_تاجير` | `collada.common.tagger` | دالة |
| `كولادا_كومون_داي_بروكين_ريف_خطأ` | `collada.common.DaeBrokenRefError` | دالة |
| `كولادا_كومون_داي_خطأ` | `collada.common.DaeError` | دالة |
| `كولادا_كومون_داي_ساف_فاليداتيون_خطأ` | `collada.common.DaeSaveValidationError` | دالة |
| `كولادا_كومون_داي_مالفورميد_خطأ` | `collada.common.DaeMalformedError` | دالة |
| `كولادا_كومون_داي_وبجيكت` | `collada.common.DaeObject` | دالة |
| `كولادا_كومون_داي_وبجيكت_حمّل` | `collada.common.DaeObject.load` | دالة |
| `كولادا_كومون_داي_وبجيكت_ساف` | `collada.common.DaeObject.save` | دالة |
| `كولادا_كومون_داي_ونسوبورتيد_خطأ` | `collada.common.DaeUnsupportedError` | دالة |
| `كولادا_كومون_داي_ينكومبليت_خطأ` | `collada.common.DaeIncompleteError` | دالة |
| `كولادا_كونترولير_باوند_سكين` | `collada.controller.BoundSkin` | دالة |
| `كولادا_كونترولير_باوند_سكين_بريميتيف` | `collada.controller.BoundSkinPrimitive` | دالة |
| `كولادا_كونترولير_باوند_سكين_بريميتيف_شابيس` | `collada.controller.BoundSkinPrimitive.shapes` | دالة |
| `كولادا_كونترولير_باوند_سكين_بريميتيفيس` | `collada.controller.BoundSkin.primitives` | دالة |
| `كولادا_كونترولير_باوند_سكين_جلب_جوينت` | `collada.controller.BoundSkin.getJoint` | دالة |
| `كولادا_كونترولير_باوند_سكين_جلب_ويغت` | `collada.controller.BoundSkin.getWeight` | دالة |
| `كولادا_كونترولير_باوند_كونترولير` | `collada.controller.BoundController` | دالة |
| `كولادا_كونترولير_باوند_مورف` | `collada.controller.BoundMorph` | دالة |
| `كولادا_كونترولير_سكين` | `collada.controller.Skin` | دالة |
| `كولادا_كونترولير_سكين_بيند` | `collada.controller.Skin.bind` | دالة |
| `كولادا_كونترولير_سكين_حمّل` | `collada.controller.Skin.load` | دالة |
| `كولادا_كونترولير_كونترولير` | `collada.controller.Controller` | دالة |
| `كولادا_كونترولير_كونترولير_بيند` | `collada.controller.Controller.bind` | دالة |
| `كولادا_كونترولير_كونترولير_حمّل` | `collada.controller.Controller.load` | دالة |
| `كولادا_كونترولير_مورف` | `collada.controller.Morph` | دالة |
| `كولادا_كونترولير_مورف_بيند` | `collada.controller.Morph.bind` | دالة |
| `كولادا_كونترولير_مورف_حمّل` | `collada.controller.Morph.load` | دالة |
| `كولادا_كونترولير_مورف_ساف` | `collada.controller.Morph.save` | دالة |
| `كولادا_ليغت_امبينت_ليغت` | `collada.light.AmbientLight` | دالة |
| `كولادا_ليغت_امبينت_ليغت_بيند` | `collada.light.AmbientLight.bind` | دالة |
| `كولادا_ليغت_امبينت_ليغت_حمّل` | `collada.light.AmbientLight.load` | دالة |
| `كولادا_ليغت_امبينت_ليغت_ساف` | `collada.light.AmbientLight.save` | دالة |
| `كولادا_ليغت_باوند_امبينت_ليغت` | `collada.light.BoundAmbientLight` | دالة |
| `كولادا_ليغت_باوند_بوينت_ليغت` | `collada.light.BoundPointLight` | دالة |
| `كولادا_ليغت_باوند_ديريكتيونال_ليغت` | `collada.light.BoundDirectionalLight` | دالة |
| `كولادا_ليغت_باوند_سبوت_ليغت` | `collada.light.BoundSpotLight` | دالة |
| `كولادا_ليغت_باوند_ليغت` | `collada.light.BoundLight` | دالة |
| `كولادا_ليغت_بوينت_ليغت` | `collada.light.PointLight` | دالة |
| `كولادا_ليغت_بوينت_ليغت_بيند` | `collada.light.PointLight.bind` | دالة |
| `كولادا_ليغت_بوينت_ليغت_حمّل` | `collada.light.PointLight.load` | دالة |
| `كولادا_ليغت_بوينت_ليغت_ساف` | `collada.light.PointLight.save` | دالة |
| `كولادا_ليغت_ديريكتيونال_ليغت` | `collada.light.DirectionalLight` | دالة |
| `كولادا_ليغت_ديريكتيونال_ليغت_بيند` | `collada.light.DirectionalLight.bind` | دالة |
| `كولادا_ليغت_ديريكتيونال_ليغت_حمّل` | `collada.light.DirectionalLight.load` | دالة |
| `كولادا_ليغت_ديريكتيونال_ليغت_ساف` | `collada.light.DirectionalLight.save` | دالة |
| `كولادا_ليغت_سبوت_ليغت` | `collada.light.SpotLight` | دالة |
| `كولادا_ليغت_سبوت_ليغت_بيند` | `collada.light.SpotLight.bind` | دالة |
| `كولادا_ليغت_سبوت_ليغت_حمّل` | `collada.light.SpotLight.load` | دالة |
| `كولادا_ليغت_سبوت_ليغت_ساف` | `collada.light.SpotLight.save` | دالة |
| `كولادا_ليغت_ليغت` | `collada.light.Light` | دالة |
| `كولادا_ليغت_ليغت_حمّل` | `collada.light.Light.load` | دالة |
| `كولادا_لينيسيت_باوند_سطر_ضبط` | `collada.lineset.BoundLineSet` | دالة |
| `كولادا_لينيسيت_باوند_سطر_ضبط_أسطر` | `collada.lineset.BoundLineSet.lines` | دالة |
| `كولادا_لينيسيت_باوند_سطر_ضبط_شابيس` | `collada.lineset.BoundLineSet.shapes` | دالة |
| `كولادا_لينيسيت_سطر` | `collada.lineset.Line` | دالة |
| `كولادا_لينيسيت_سطر_ضبط` | `collada.lineset.LineSet` | دالة |
| `كولادا_لينيسيت_سطر_ضبط_بيند` | `collada.lineset.LineSet.bind` | دالة |
| `كولادا_لينيسيت_سطر_ضبط_حمّل` | `collada.lineset.LineSet.load` | دالة |
| `كولادا_ماتيريال_C_يماج` | `collada.material.CImage` | دالة |
| `كولادا_ماتيريال_C_يماج_جلب_بيانات` | `collada.material.CImage.getData` | دالة |
| `كولادا_ماتيريال_C_يماج_جلب_عشري_اري` | `collada.material.CImage.getFloatArray` | دالة |
| `كولادا_ماتيريال_C_يماج_جلب_وينت_اري` | `collada.material.CImage.getUintArray` | دالة |
| `كولادا_ماتيريال_C_يماج_جلب_يماج` | `collada.material.CImage.getImage` | دالة |
| `كولادا_ماتيريال_C_يماج_حمّل` | `collada.material.CImage.load` | دالة |
| `كولادا_ماتيريال_C_يماج_ساف` | `collada.material.CImage.save` | دالة |
| `كولادا_ماتيريال_C_يماج_ضبط_بيانات` | `collada.material.CImage.setData` | دالة |
| `كولادا_ماتيريال_داي_ميسينج_سامبلير_2_D` | `collada.material.DaeMissingSampler2D` | دالة |
| `كولادا_ماتيريال_سامبلير_2_D` | `collada.material.Sampler2D` | دالة |
| `كولادا_ماتيريال_سامبلير_2_D_حمّل` | `collada.material.Sampler2D.load` | دالة |
| `كولادا_ماتيريال_سامبلير_2_D_ساف` | `collada.material.Sampler2D.save` | دالة |
| `كولادا_ماتيريال_سورفاك` | `collada.material.Surface` | دالة |
| `كولادا_ماتيريال_سورفاك_حمّل` | `collada.material.Surface.load` | دالة |
| `كولادا_ماتيريال_سورفاك_ساف` | `collada.material.Surface.save` | دالة |
| `كولادا_ماتيريال_طبّق` | `collada.material.Map` | دالة |
| `كولادا_ماتيريال_طبّق_حمّل` | `collada.material.Map.load` | دالة |
| `كولادا_ماتيريال_طبّق_ساف` | `collada.material.Map.save` | دالة |
| `كولادا_ماتيريال_ماتيريال` | `collada.material.Material` | دالة |
| `كولادا_ماتيريال_ماتيريال_حمّل` | `collada.material.Material.load` | دالة |
| `كولادا_ماتيريال_ماتيريال_ساف` | `collada.material.Material.save` | دالة |
| `كولادا_ماتيريال_وباكوي_MODE` | `collada.material.OPAQUE_MODE` | دالة |
| `كولادا_ماتيريال_يفيكت` | `collada.material.Effect` | دالة |
| `كولادا_ماتيريال_يفيكت_الموست_يكوال` | `collada.material.Effect.almostEqual` | دالة |
| `كولادا_ماتيريال_يفيكت_جلب_يفيكت_باراميتيرس` | `collada.material.Effect.getEffectParameters` | دالة |
| `كولادا_ماتيريال_يفيكت_حمّل` | `collada.material.Effect.load` | دالة |
| `كولادا_ماتيريال_يفيكت_ساف` | `collada.material.Effect.save` | دالة |
| `كولادا_وتيل_إلى_ونيت_فيك` | `collada.util.toUnitVec` | دالة |
| `كولادا_وتيل_تشيك_ساورك` | `collada.util.checkSource` | دالة |
| `كولادا_وتيل_دوت_ف_3` | `collada.util.dot_v3` | دالة |
| `كولادا_وتيل_فالموست_يكوال` | `collada.util.falmostEqual` | دالة |
| `كولادا_وتيل_نورماليز_ف_3` | `collada.util.normalize_v3` | دالة |
| `كولادا_وتيل_ينديكسيد_قائمة` | `collada.util.IndexedList` | دالة |
| `كولادا_وتيل_ينديكسيد_قائمة_أدرج` | `collada.util.IndexedList.insert` | دالة |
| `كولادا_وتيل_ينديكسيد_قائمة_ألحق` | `collada.util.IndexedList.append` | دالة |
| `كولادا_وتيل_ينديكسيد_قائمة_احذف` | `collada.util.IndexedList.remove` | دالة |
| `كولادا_وتيل_ينديكسيد_قائمة_اسحب` | `collada.util.IndexedList.pop` | دالة |
| `كولادا_وتيل_ينديكسيد_قائمة_جلب` | `collada.util.IndexedList.get` | دالة |
| `كولادا_وتيل_ينديكسيد_قائمة_مدّد` | `collada.util.IndexedList.extend` | دالة |
| `كولادا_اسيت_UP_AXIS_X_UP` | `collada.asset.UP_AXIS.X_UP` | ثابت |
| `كولادا_اسيت_UP_AXIS_Y_UP` | `collada.asset.UP_AXIS.Y_UP` | ثابت |
| `كولادا_اسيت_UP_AXIS_Z_UP` | `collada.asset.UP_AXIS.Z_UP` | ثابت |
| `كولادا_ستشيما_XML_XSD` | `collada.schema.XML_XSD` | ثابت |
| `كولادا_ستشيما_كولادا_ستشيما_1_4_1` | `collada.schema.COLLADA_SCHEMA_1_4_1` | ثابت |
| `كولادا_كسملوتيل_HAVE_LXML` | `collada.xmlutil.HAVE_LXML` | ثابت |
| `كولادا_كسملوتيل_كولادا_NS` | `collada.xmlutil.COLLADA_NS` | ثابت |
| `كولادا_كومون_كولادا_NS` | `collada.common.COLLADA_NS` | ثابت |
| `كولادا_ماتيريال_وباكوي_MODE_A_ONE` | `collada.material.OPAQUE_MODE.A_ONE` | ثابت |
| `كولادا_ماتيريال_وباكوي_MODE_RGB_ZERO` | `collada.material.OPAQUE_MODE.RGB_ZERO` | ثابت |
