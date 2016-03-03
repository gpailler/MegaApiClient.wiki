You can retrieve progression of an upload or a download by implementing your own stream or by using Async methods on .Net 4.5 library version.

Here is an example with a custom progression stream:

```csharp
public void UploadWithProgression()
{
    string filepath = "filetoupload";
    using (var stream = new ProgressionStream(new FileStream(filepath), this.PrintProgression))
    {
        var parent = client.GetNodes().FirstOrDefault(x => x.Type == NodeType.Root);
        client.Upload(stream, Path.GetFileName(filepath), parent);
    }
}

public void DownloadWithProgression()
{
    using (var fileStream = new FileStream(filePath, FileMode.Create))
    {
        using (var downloadStream = new ProgressionStream(client.Download(node), this.PrintProgression))
        {
            downloadStream .CopyTo(fileStream);
        }
    }
}

private void PrintProgression(double progression)
{
    Console.WriteLine(progression);
}
```

```csharp
public class ProgressionStream : Stream
{
    public delegate void ProgressionHandler(double progression);

    private Stream _sourceStream;
    private ProgressionHandler _progressionHandler;

    public ProgressionStream(Stream sourceStream, ProgressionHandler progressionHandler)
    {
        this._sourceStream = sourceStream;
        this._progressionHandler = progressionHandler;
    }

    public override int Read(byte[] array, int offset, int count)
    {
        this._progressionHandler(this.Position / (double)this.Length * 100);

        return this._sourceStream.Read(array, offset, count);
    }

    public override bool CanRead
    {
        get
        {
            return this._sourceStream.CanRead;
        }
    }

    public override bool CanSeek
    {
        get
        {
            return this._sourceStream.CanSeek;
        }
    }

    public override bool CanWrite
    {
        get
        {
            return this._sourceStream.CanWrite;
        }
    }

    public override long Length
    {
        get
        {
            return this._sourceStream.Length;
        }
    }

    public override long Position
    {
        get
        {
            return this._sourceStream.Position;
        }

        set
        {
            this._sourceStream.Position = value;
        }
    }

    public override void Flush()
    {
        this._sourceStream.Flush();
    }

    public override long Seek(long offset, SeekOrigin origin)
    {
        return this._sourceStream.Seek(offset, origin);
    }

    public override void SetLength(long value)
    {
        this._sourceStream.SetLength(value);
    }

    public override void Write(byte[] buffer, int offset, int count)
    {
        this._sourceStream.Write(buffer, offset, count);
    }
}
```