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

#### 2. predictor.run(tensor,callback)

- tensor \<Tensor\>

- callback \<Function\>

# Class: Model

Provide a unified wrapped model Object for all kinds of DL framework models.

#### 1. Class Method: Model.load(path)

- path \<string\> |\<Buffer\>

Returns a new Model object.

#### 2. Class Method: Model.import(parameters,[type])

- parameters \<Object\>

```
- input_shape <Array\>	
- mean <string> | <Buffer> | <Array>
- def_file <string> | <Buffer>	
- params_file <string> | <Buffer>
```

- type \<string\>: "tensorflow" | "caffe" | "mxnet"

example:

```
var parameters = {
     input_shape: [224,224,3],
     def_file:"../model-zoo/mxnet/inception/Inception-BN-symbol.json",
     params_file:"../model-zoo/mxnet/inception/Inception-BN-0126.params",
	mean: [112,112,112]
	
 }
```

Returns a new Model object imported from other DL framework model.

#### 3. model.save(path)

- path \<string\>

Returns true if the model is successfully saved, else returns false.

#### 4. model.infer(parameters)

- parameters \<Object\>

Return a inferred framework type name.

# Class: Tensor

Provide a unified wrapped data Object.

#### 1. new Tensor(img)

- img \<Image\>

Returns a new Tensor object with img file wrapped in.

#### 2. new Tensor(array[,shape])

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

# cv Module

# Class: Image (v1)

#### 1. new Image(path)

- path \<string\> | \<Buffer\>

Returns a new Image object.

#### 2. Class Method: Image.namedWindow(str)

- str \<string\>

#### 3. Class Method: Image.show(str,image)

- str \<string\>

- image \<Image\>

#### 4. Class Method: Image.waitKey()

#### 5. image.rectangle(arr)

# Class: Transformer

#### 1. new Transformer()

#### 2. tf.process(image)

- image \<Image\>

Returns a new Image object.

#### 3. tf.setShape(arr)

- arr <Array>

#### 4. tf.setMean(mean)

- mean <Array> | <Buffer>

#### 5. tf.setScale(s)

- s <Number>

---

# Class: Image  (v2: chain-like)

#### 1. new Image(path)

- path \<string\> | \<Buffer\>

Returns a new Image object.

#### 2. Class Method: Image.namedWindow(str)

- str \<string\>

#### 3. Class Method: Image.show(str,image)

- str \<string\>

- image \<Image\>

#### 4. Class Method: Image.waitKey()

#### 5. image.reshape(arr)

#### 6. image.resize(arr)

#### 7. image.normalize()

#### 9. image.mean()

#### 8. image.rectangle(arr)



