This `Connection` uses [SimpleJson](https://github.com/6A/mini/blob/master/SimpleJson), a JSON serializer and deserializer written in a single file, to establish a connection to any `Stream`, or a file.

```
/// <summary>
/// Simple connection to a Nucleus database, using <see cref="SimpleJson"/>.
/// </summary>
public sealed class Connection : CoreConnection
{
    private readonly Stream stream;

    protected override Stream RWStream
    {
        get { return stream; }
    }

    protected override T Deserialize<T>(byte[] bytes)
    {
        return SimpleJson.Deserialize<T>(Encoding.UTF8.GetString(bytes));
    }

    protected override byte[] Serialize<T>(T obj)
    {
        return Encoding.UTF8.GetBytes(SimpleJson.Serialize(obj));
    }

    /// <summary>
    /// Initialize a new <see cref="Connection"/> to a file.
    /// </summary>
    /// <param name="filename">The file in which data will be stored.</param>
    public Connection(string filename)
    {
        this.stream = new FileStream(filename, FileMode.OpenOrCreate, FileAccess.ReadWrite);
        Initialize();
    }

    /// <summary>
    /// Initialize a new <see cref="Connection"/> which stores data in
    /// any read-write-seek-resize <see cref="Stream"/>.
    /// </summary>
    public Connection(Stream stream)
    {
        if (!stream.CanRead)
            throw new IOException($"{nameof(stream)} must be readable.");
        if (!stream.CanWrite)
            throw new IOException($"{nameof(stream)} must be writable.");
        if (!stream.CanSeek)
            throw new IOException($"{nameof(stream)} must be seekable.");

        this.stream = stream;
        Initialize();
    }
}
```