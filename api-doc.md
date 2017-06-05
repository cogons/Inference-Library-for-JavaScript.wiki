# Bagua Module

# Function

#### 1. Bagua.setMode(str)

str \<String\>: "CPU" || "GPU"

#### 2. Bagua.version()

Returns a string describing the version of the underlying Bagua runtime.

# Class: Executor

#### 1. new Executor(model)

- model \<Model\>

Returns a new Executor object.

#### 2. exec.runSync(blob)

- blob \<Blob\>

Synchronous version of exec.run()

Returns a new Blob object as output.

#### 3. exec.run(blob,callback)

- blob \<Blob\>

- callback \<Function\>

#### 4. exec.close()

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

# Class: Blob

Provide a unified wrapped data Object.

#### 1. new Blob(img)

- img \<Image\>

Returns a new Blob object with img file wrapped in.

#### 2. new Blob(array,shape)

- array \<Array\>

- shape \<Shape\>

Returns a new Blob object.

#### 3. blob.shape()

Returns a array of blob dimensions.

#### 4. blob.size()

Returns number of elements in the array.

#### 5. blob.ndim()

Returns the number of dimensions of this array.

#### 6. blob.dtype()

Returns the datatype of the blob.

#### 7. blob.data()

Returns the array of data of blob. (?)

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

#### 3. tf.setShape()

#### 4. tf.setMean()

#### 5. tf.setScale()

# Class: VideoCapture

#### 1. new VideoCapture()

#### 2. vc.open()

#### 3. vc.read()

#### 4. vc.close()

