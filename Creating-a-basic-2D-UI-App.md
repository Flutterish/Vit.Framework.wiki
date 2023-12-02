# Required add-ons
The first thing you need is a windowing host and 2D rendering.
One of the windowing hosts you might want to use is `Vit.Framework.Windowing.Sdl`, and the 2D rendering add-on is `Vit.Framework.TwoD`.
You will also need a way to display text, for which you can use `Vit.Framework.Text.Fonts.OpenType`.

# Creating a template app
In the 2D add-on, the `Basic2DApp` class will setup most of the things you need. After that, all you have to do is specify how the app will operate:
* override `GetHost` and return the windowing host, for example the `SdlHost`. This will choose how the main window for your app is created.
```cs
protected override Host GetHost () {
    return new SdlHost( primaryApp: this ); // SDL creates an event app thread which attaches to the primary app's thread runner
}
```
* override `SelectGraphicsApi` and select one of the graphics api identifiers from the available ones. This is usually done with the `GraphicsApiType.KnownName` property, or you can include a specific graphics backend such as `Vit.Framework.Graphics.Vulkan` and compare the identifier to `VulkanApi.GraphicsApiType`.
```cs
protected override GraphicsApiType SelectGraphicsApi ( IEnumerable<GraphicsApiType> available ) {
    return available.First( x => x.KnownName == KnownGraphicsApiName.Vulkan );
}
```
* override `CreateRoot` and create the root drawable. Since we are making a UI app, we will create a `ViewportContainer`. Since the window's NDC (normalized device coordinates) range from -1 to 1, we will set the `Position` to `(-1, -1)` (bottom left) and later stretch it to contain the whole window. We will also select a `TargetSize`, which will tell us how big the UI is supposed to be. The UI components inside the viewport container will think the window is that size, expanded in one direction when the aspect ratios dont match. This makes sure that the UI looks correct on all screen/window sizes.
```cs
protected override ViewportContainer CreateRoot () {
    return new() {
        TargetSize = (1920, 1080),
        Position = (-1, -1)
    };
}
```
* optionally, we can create our own shaders at this point, by overriding `PopulateShaderStore`. We will not do that right now.
* also, we can create textures by overriding `PopulateTextureStore`. This is not needed right now.
* override `PopulateFontStore` and create the fonts you will use. The framework default fonts are Consolas and Twemoji, but you can choose whatever you want. The simplest way to load a font is using `OpenTypeFont` with a file stream. You could embed the font into the assembly and use that, but for simplicity, a font file is good enough.
```cs
protected override void PopulateFontStore ( FontStore fonts ) {
    var consolas = new OpenTypeFont( new ReopenableFileStream( "./CONSOLA.TTF" ) );
    var twemoji = new OpenTypeFont( new ReopenableFileStream( "./Twemoji.ttf" ) );
    fonts.AddFont( FontStore.DefaultFont, consolas );     // "Default" fonts are used by drawable text when no font collection is specified
    fonts.AddFont( FontStore.DefaultEmojiFont, twemoji );
    fonts.AddFont( FrameworkUIScheme.Font, consolas );    // "FrameworkUIScheme" fonts are used in `Basic*` UI components.
    fonts.AddFont( FrameworkUIScheme.EmojiFont, twemoji );
}
```
* override `OnInitialized`. We will load the root viewport here, and add visual debug tools.
```cs
new protected ViewportContainer Root => (ViewportContainer)base.Root;
protected override void OnInitialized () {
    Window.Title = $"My 2D UI App!";

    Root.AddChild( ..., new() { // here you can include your actual UI, the the following things are overlays
        Size = new( 1f.Relative() )
    } );

    Root.AddChild( new FpsCounter(), new() {
        Origin = Anchor.BottomLeft,
        Anchor = Anchor.BottomLeft
    } );

    Root.AddChild( new DrawVisualizer( Root ), new() { // The draw visualizer can be opened with F1
        Size = new( 1f.Relative() )
    } );

    // a component needs to be loaded to work. They are automatically loaded when added to an already loaded parent, but the root has no parent
    Root.Load( Dependencies );
}
```
## Update Thread
The next thing we need to add is an update thread. Create a class that extends the `UpdateThread` class:
* create a constructor. We will create input trackers and a UI event source. Also keep track of the window so we can resize the viewport container.
```cs
Window window;
UIEventSource uiEventSource;
InputTrackerCollection inputTrackers;
new protected ViewportContainer Root => (ViewportContainer)base.Root;

public MyUpdateThread ( ..., Window window ) : base( ... ) {
    inputTrackers = window.CreateInputTrackers();
    inputTrackers.BindTrackerState( detected: onTrackerDetected, lost: onTrackerLost );
    uiEventSource = new( Root, dependencies );
    this.window = window;
}
```
* forward the tracker events to the UI event source.
```cs
void onTrackerDetected ( IInputTracker detected ) {
    detected.InputEventEmitted += onInputEventEmitted;
}

void onTrackerLost ( IInputTracker lost ) {
    lost.InputEventEmitted -= onInputEventEmitted;
}

void onInputEventEmitted ( IInputTracker src, TimestampedEvent e ) {
    uiEventSource.TriggerEvent( e );
}
```
* override `Initialize`. We will add the tab-over overlay from the UI event source. It allows us to navigate using the tab key.
```cs
protected override bool Initialize () {
    Root.AddChild( uiEventSource.TabVisualizer, new() {
        Size = new( 1f.Relative() )
    } );
    return true;
}
```
* override `OnUpdate`. We will poll events and update the root logically and compute its layout.
```cs
protected override void OnUpdate () {
    if ( !Root.IsLoaded )
        return;

    inputTrackers.Update();

    Root.Size = window.Size.Cast<float>();
    foreach ( var i in inputTrackers.Trackers ) {
        i.Update();
    }

    Root.Update();
    Root.ComputeLayout();
}
```
* finally, override `Dispose` and create the thread in the app.
```cs
protected override void Dispose ( bool disposing ) {
    inputTrackers.Dispose();
    Root.Unload();
    base.Dispose( disposing );
}
```
```cs
protected override UpdateThread CreateUpdateThread () {
    return new MyUpdateThread( ..., Window ) { RateLimit = 240 };
}
```

## Render Thread
The last thing from the setup is the render thread. Similarly extend the `RenderThread`:
* forward the constructor parameters...
* setup global uniforms and whatever else you need:
```cs
struct GlobalUniforms {
    public Matrix4x3<float> Matrix;
    public Size2<uint> ScreenSize;
}
IUniformSet globalSet = null!;
IUniformSetPool globalSetPool = null!;
IHostBuffer<GlobalUniforms> globalUniformBuffer = null!;
public override bool InitializeGraphics () {
    if ( !base.InitializeGraphics() )
        return false;

    globalUniformBuffer = Renderer.CreateUniformHostBuffer<GlobalUniforms>( 1, BufferType.Uniform, BufferUsage.CpuWrite | BufferUsage.GpuRead | BufferUsage.CpuPerFrame | BufferUsage.GpuPerFrame );

    var basic = ShaderStore.GetShader( new() {
        Vertex = BasicVertex.Description,
        Fragment = BasicFragment.Identifier
    } );
    var masked = ShaderStore.GetShader( new() {
        Vertex = MaskedVertex.Description,
        Fragment = MaskedFragment.Identifier
    } );
    var text = ShaderStore.GetShader( new() {
        Vertex = TextVertex.Description,
        Fragment = TextFragment.Identifier
    } );

    ShaderStore.CompileNew( Renderer );
    (globalSet, globalSetPool) = masked.Value.CreateUniformSet( 0 );
    globalSet.SetUniformBuffer( globalUniformBuffer, binding: 0 );
    globalSet.SetStorageBufferRaw( MaskingData.StorageBuffer, binding: 1, size: MaskingData.ByteSize );
    globalSet.SetStorageBufferRaw( MaskingData.StorageBuffer, binding: 2, size: MaskingData.ByteSize );

    basic.Value.SetUniformSet( globalSet );
    text.Value.SetUniformSet( globalSet );
    masked.Value.SetUniformSet( globalSet );

    return true;
}
```
* we also need to dispose the graphics when we are done with them. These 2 paths are also used when switching graphics backends at runtime.
```cs
protected override void DisposeGraphics () {
    globalSetPool.Dispose();
    globalUniformBuffer.Dispose();
    base.DisposeGraphics();
}
```
* lastly, we need to populate the global uniforms before rendering and create the thread.
```cs
protected override void BeforeRender () {
    // notice that the window size is cut in half - this is because in terms of NDC the viewport container spans from (-1, -1) to (0, 0).
    // the NDC correction matrix is needed as some renderers flip what Y is top and what is bottom.
    // a similar thing happens when rendering to a framebuffer, except with a UV correction matrix.
    var mat = Matrix3<float>.CreateViewport( 1, 1, Window.Width / 2, Window.Height / 2 ) * new Matrix3<float>( Renderer.CreateNdcCorrectionMatrix<float>() );
    globalUniformBuffer.UploadUniform( new GlobalUniforms {
        Matrix = new( mat ),
        ScreenSize = Window.Size
    } );
}
```
```cs
protected override RenderThread CreateRenderThread () {
    return new MyRenderThread( ... ) { RateLimit = 60 };
}
```

# Done
You now have a working 2D UI app with a window and input. All that is left is to create the UI.