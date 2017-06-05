# Bagua Module

# Function

#### 1. Bagua.setMode(str)

str \<String\>: "CPU" || "GPU"

#### 2. Bagua.version

The property is a string describing the version of the underlying Bagua runtime.

# Class: Predictor

#### 1. new Predictor(model)

- model \<Model\>

Returns a new Executor object.

#### 2. predictor.runSync(tensor)

- tensor \<Tensor\>

Synchronous version of exec.run()

Returns a new Tensor object as output.

#### 3. predictor.run(tensor,callback)

- tensor \<Tensor\>

- callback \<Function\>

#### 4. predictor.close()

Returns true if the executor is successfully closed, else returns false.

# Class: Model

Provide a unified wrapped model Object for all kinds of DL framework models.

#### 1. Class Method: Model.load(path)

- path \<string\>

Returns a new Model object.

#### 2. Class Method: Model.import(opt)

- opt \<Object\>

example:

```
var opt = {
     input: [224,224,3],
     json:"../model-zoo/mxnet/inception/Inception-BN-symbol.json",
     params:"../model-zoo/mxnet/inception/Inception-BN-0126.params"
 }
```

Returns a new Model object imported from other DL framework model.

#### 3. model.export(path)

- path \<string\>

Returns true if the model is successfully saved, else returns false.

# Class: Tensor

Provide a unified wrapped data Object.

#### 1. new Tensor(img)

- img \<Image\>

Returns a new Tensor object with img file wrapped in.

#### 2. new Tensor(array,shape)

- array \<Array\>

- shape \<Array\>

Returns a new Tensor object.

#### 3. tensor.shape

The property is a array of tensor dimensions.

#### 4. tensor.size

The property is number of elements in the array.

#### 5. tensor.ndim

The property is the number of dimensions of this array.

#### 6. tensor.dtype

The property is the datatype of the tensor.

#### 7. tensor.data

The property is the array of data of tensor.

---

# Cv Module

# Class: Image

#### 1. new Image(path)

- path \<string\>

Returns a new Image object.

#### 2. Class Method: Image.namedWindow(str)

- str \<string\>

#### 3. Class Method: Image.show(str,image)

- str \<string\>

- image \<Image\>

#### 4. Class Method: Image.waitKey()

#### 5. Class Method: image.rectangle(arr)

# Class: Transformer

#### 1. new Transformer()

#### 2. tf.process(image)

- image \<Image\>

Returns a new Image object.

#### 3. tf.setShape(arr)

- arr <Array>

#### 4. tf.setMean(arr)

- arr <Array>

#### 5. tf.setScale()

# Class: VideoCapture

#### 1. new VideoCapture()

#### 2. vc.open()

#### 3. vc.read()

#### 4. vc.close()

