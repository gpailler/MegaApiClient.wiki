You can retrieve progression of an upload or a download by implementing your own stream.
Here is an example:

```csharp
public void Upload()
{
    var client = new MegaApiClient();
    client.Login("login", "password");
    string filename = "filetoupload";
    using (var stream = new ProgressionFileStream(filename, this.PrintProgression))
    {
        var parent = client.GetNodes().FirstOrDefault(x => x.Type == NodeType.Root);
        client.Upload(stream, Path.GetFileName(filename), parent);
    }
}

private void PrintProgression(double progression)
{
    Console.WriteLine(progression);
}
```

```csharp
class ProgressionFileStream : FileStream
{
    public delegate void ProgressionHandler(double progression);

    private readonly ProgressionHandler _progressionHandler;

    public ProgressionFileStream(string filename, ProgressionHandler progressionHandler)
        : base(filename, FileMode.Open)
    {
        this._progressionHandler = progressionHandler;
    }

    // Overwrite similar Write method if you want progression for download
    public override int Read(byte[] array, int offset, int count)
    {
        // This method is called for each 16 bytes block to encrypt so you
        // probably need to customize the code to send less progression events
        this._progressionHandler(this.Position / (double)this.Length * 100);

        return base.Read(array, offset, count);
    }
}
```