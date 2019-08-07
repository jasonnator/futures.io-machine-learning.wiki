# TensorFlow Serving in Docker

This is a write up on how to run TensorFlow Serving in a Docker container.  I went off of several documentation pages but mostly, [TensorFlow Serving Official Example].

## Assumptions
 - Docker will host the TensorFlow environment.
 - A toy model `half_plus_two` will be used.
 - I am only using REST calls for testing, not gRPC.
 - I am using Windows Powershell for all commands.  I have tried Windows cmd but ran into significant problems.
 - Windows based machine.  The steps **should** work identical in a Linux based OS but I have not personally verified that.

## Steps
1. Pull the latest TF Serving docker image. `docker pull tensorflow/serving`.  You can always verify your docker images by `docker image ls -a`.
2. Clone the latest code from the TensorFlow git repository. `git clone https://github.com/tensorflow/serving.
	1. Note:  When running the git clone command.  Whatever your current working directory is in PowerShell i.e. `C:\Users\John Doe`, there will be a `serving` directory created and the git repository will be cloned into that directory.  For simplicity, I was in my root `C:\` when I ran the git clone command resulting in all contents being copied into `C:\serving`.  This is not what I recommend for production.
2. Wherever you cloned the git repository, change directory into that folder `cd serving` which in my case results in `C:\serving`
3. Run a docker container.  There are several considerations for this step so follow closely.  This is where 99% of my errors occurred. `docker run -d -t --rm -p 8501:8501 --name=tfServing --mount type=bind,source="C:\serving\tensorflow_serving\servables\tensorflow\testdata\saved_model_half_plus_two_cpu",target=/models/half_plus_two -e MODEL_NAME=half_plus_two tensorflow/serving`
	1. `docker run` self explanatory.  Check [Docker run reference] for all command line flags (there are a lot).
	2. `-d` this runs the instance in detached mode so you can keep working in the current PowerShell window.  Alternatively, you could use `-it` for interactive mode.
	3. `-t` allocate a psuedo-TTY.  Not sure but all examples I saw had this so I pushed the I believe button.
	4. `--rm` this is a clean up flag that ensure the container will stop itself once it exits
	5. `-p 8501:8501` specify the ports which will be mapped.  Mapping is host:container so when we specify `4444:8501`, port 8501 on the container will be mapped to the host port 4444.
	6. `--name=tfServing` this is a convenience flag that allows a human readable name to be used in commands instead of a hash.  Example: `docker container stop tfServing` (if you didn't use the `--rm` flag)
	7. `--mount` a mount point will be given.  This was the cause for most of the trouble I had.
	8. `type=bind,source="C:\serving\<shortened>\saved_model_half_plus_two_cpu",target=/models/half_plus_two` the import bit to note here is the source is whatever is on the host machine and the target is what is in the docker container.
	9. `-e` environment variable will be specified
	10. `MODEL_NAME=half_plus_two` this is setting the environment variable `MODEL_NAME`
	11. `tensorflow/serving` this is the actual docker image you will run.  You can also specify different tags such as `tensorflow/serving:latest` (latest is implied but there could be other builds you want to try)

## Get a Prediction
Now that there is a docker container up and running, it's time to query it and get a prediction out of the served model (half_plus_two in this example)

### Using cURL

Initally, I used cURL just for simplicity to ensure I had everything set up properly.  Once I received the expected prediction output, I moved on to C# implementation.

 - NOTE: the standard cURL I had in my installation (I believe it came along with git) refused to work.  I ran `Get-Alias curl` which return something about cmdlet Invoke-WebRequest....supply Uri:
 - The work-around ended up being using the specific curl in my Anaconda3 folder located in `Users\...your user account...\Anaconda3\Library\bin`
 - The other issue that caused me absolute FITS was escaping the double quotes.  Ensure you escape any double quote within your string
 - `C:\...\Anaconda3\Library\bin> .\curl.exe -d '{\"instances\": [1.0, 2.0, 5.0]}' -X POST http://localhost:8501/v1/models/half_plus_two:predict`
	 - Results in  `"predictions": [2.5, 3.0, 4.5]`

### Using CSharp
See unit test project `TensorFlowTesting` for more details.  Dependencies used: 
 - Newtonsoft.Json
 - System.Net.Http

```csharp
private const string jsonData = "{\"instances\": [1.0, 2.0, 5.0]}";
private const string restRequestString = "http://localhost:8501/v1/models/half_plus_two:predict";

/// <summary>
/// Powershell command used:
/// docker run -d -t --rm -p 8501:8501 --name=tfServing --mount type=bind,source="C:\Users\Administrator\Documents\serving\tensorflow_serving\servables\tensorflow\testdata\saved_model_half_plus_two_cpu",target=/models/half_plus_two -e MODEL_NAME=half_plus_two tensorflow/serving
/// </summary>
[TestMethod]
public void TestTensorFlowServingWebReqeuest()
{
    string result = string.Empty;

    HttpWebRequest request = (HttpWebRequest)WebRequest.Create(restRequestString);
    request.ContentType = "application/json";
    request.Method = "POST";

    try
    {
        using (StreamWriter streamWriter = new StreamWriter(request.GetRequestStream()))
        {
            streamWriter.Write(jsonData);
        }
    }
    catch (System.Net.WebException exception)
    {
        Assert.Fail("TensorFlow Serving is not running.");
    }

    HttpWebResponse response = (HttpWebResponse)request.GetResponse();
    using (StreamReader streamReader = new StreamReader(response.GetResponseStream()))
    {
        result = streamReader.ReadToEnd();
    }

    Dictionary<string, double[]> data = JsonConvert.DeserializeObject<Dictionary<string, double[]>>(result);

    Assert.AreEqual(data.Keys.ToList()[0], "predictions");

    double[] dataArray = data.Values.ToArray()[0];
    Assert.AreEqual(dataArray.Length, 3);

    Assert.AreEqual(dataArray[0], 2.5);
    Assert.AreEqual(dataArray[1], 3.0);
    Assert.AreEqual(dataArray[2], 4.5);
}
```

[TensorFlow Serving Official Example]: https://www.tensorflow.org/tfx/serving/docker#serving_example
[Docker run reference]: https://docs.docker.com/engine/reference/run/