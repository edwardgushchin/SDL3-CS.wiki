# SDL_ttf API

[Back to API Reference](API-Reference)

Font loading, text shaping, measurement, and rendering functions.

- Functions: 125
- Functions with XML docs: 125

## `TTF`

### `TTF.AddFallbackFont`

```csharp
public static bool AddFallbackFont(IntPtr font, IntPtr fallback);
```

**SDL declaration**

extern SDL_DECLSPEC bool SDLCALL TTF_AddFallbackFont(TTF_Font *font, TTF_Font *fallback);

Add a fallback font.

Add a font that will be used for glyphs that are not in the current font. The fallback font should have the same size and style as the current font.

If there are multiple fallback fonts, they are used in the order added.

This updates any TTF_Text objects using this font.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr font.Name) | $directionIntPtr | the font to modify. |
| $(IntPtr fallback.Name) | $directionIntPtr | the font to add as a fallback. |

**Returns**

`true` on success or `false` on failure; call `SDL.GetError` for more information.

**Thread safety**

This function should be called on the thread that created both fonts.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.AddFallbackFont(System.IntPtr,System.IntPtr)`

### `TTF.AppendTextString`

```csharp
public static bool AppendTextString(IntPtr text, string string, UIntPtr length);
```

**SDL declaration**

extern SDL_DECLSPEC bool SDLCALL TTF_AppendTextString(TTF_Text *text, const char *string, size_t length);

Append UTF-8 text to a text object. This function may cause the internal text representation to be rebuilt.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr text.Name) | $directionIntPtr | the `TTF.TTFText` to modify. |
| $(System.String string.Name) | $directionstring | the UTF-8 text to insert. |
| $(UIntPtr length.Name) | $directionUIntPtr | the length of the text, in bytes, or 0 for `null` terminated text. |

**Returns**

`true` on success or `false` on failure; call `SDL.GetError` for more information.

**Thread safety**

This function should be called on the thread that created the text.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.AppendTextString(System.IntPtr,System.String,System.UIntPtr)`

### `TTF.ClearFallbackFonts`

```csharp
public static void ClearFallbackFonts(IntPtr font);
```

**SDL declaration**

extern SDL_DECLSPEC void SDLCALL TTF_ClearFallbackFonts(TTF_Font *font);

Remove all fallback fonts.

This updates any TTF_Text objects using this font.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr font.Name) | $directionIntPtr | the font to modify. |

**Thread safety**

This function should be called on the thread that created the font.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.ClearFallbackFonts(System.IntPtr)`

### `TTF.CloseFont`

```csharp
public static void CloseFont(IntPtr font);
```

**SDL declaration**

extern SDL_DECLSPEC void SDLCALL TTF_CloseFont(TTF_Font *font);

Dispose of a previously-created font.

Call this when done with a font. This function will free any resources associated with it. It is safe to call this function on `null`, for example on the result of a failed call to `TTF.OpenFont`.

The font is not valid after being passed to this function. String pointers from functions that return information on this font, such as `TTF.GetFontFamilyName` and `TTF.GetFontStyleName`, are no longer valid after this call, as well.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr font.Name) | $directionIntPtr | the font to dispose of. |

**Thread safety**

This function should not be called while any other thread is using the font.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.CloseFont(System.IntPtr)`

### `TTF.CopyFont`

```csharp
public static IntPtr CopyFont(IntPtr existingFont);
```

**SDL declaration**

extern SDL_DECLSPEC TTF_Font * SDLCALL TTF_CopyFont(TTF_Font *existing_font);

Create a copy of an existing font.

The copy will be distinct from the original, but will share the font file and have the same size and style as the original.

When done with the returned TTF_Font, use `TTF.CloseFont` to dispose of it.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr existingFont.Name) | $directionIntPtr | the font to copy. |

**Returns**

a valid TTF_Font, or `null` on failure; call `SDL.GetError` for more information.

**Thread safety**

This function should be called on the thread that created the original font.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.CopyFont(System.IntPtr)`

### `TTF.CreateGPUTextEngine`

```csharp
public static IntPtr CreateGPUTextEngine(IntPtr device);
```

**SDL declaration**

extern SDL_DECLSPEC TTF_TextEngine * SDLCALL TTF_CreateGPUTextEngine(SDL_GPUDevice *device);

Create a text engine for drawing text with the SDL GPU API.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr device.Name) | $directionIntPtr | the SDL_GPUDevice to use for creating textures and drawing text. |

**Returns**

a TTF_TextEngine object or `null` on failure; call `SDL.GetError` for more information.

**Thread safety**

This function should be called on the thread that created the device.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.CreateGPUTextEngine(System.IntPtr)`

### `TTF.CreateGPUTextEngineWithProperties`

```csharp
public static IntPtr CreateGPUTextEngineWithProperties(uint props);
```

**SDL declaration**

extern SDL_DECLSPEC TTF_TextEngine * SDLCALL TTF_CreateGPUTextEngineWithProperties(SDL_PropertiesID props);

Create a text engine for drawing text with the SDL GPU API, with the specified properties.

These are the supported properties:

- `TTF.Props.GPUTextEngineDevice`: the SDL_GPUDevice to use for creating textures and drawing text.
- `TTF.Props.GPUTextEngineAtlasTextureSize`: the size of the texture atlas

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(UInt32 props.Name) | $directionuint | the properties to use. |

**Returns**

a TTF_TextEngine object or `null` on failure; call `SDL.GetError` for more information.

**Thread safety**

This function should be called on the thread that created the device.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.CreateGPUTextEngineWithProperties(System.UInt32)`

### `TTF.CreateRendererTextEngine`

```csharp
public static IntPtr CreateRendererTextEngine(IntPtr renderer);
```

**SDL declaration**

extern SDL_DECLSPEC TTF_TextEngine * SDLCALL TTF_CreateRendererTextEngine(SDL_Renderer *renderer);

Create a text engine for drawing text on an SDL renderer.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr renderer.Name) | $directionIntPtr | the renderer to use for creating textures and drawing text. |

**Returns**

a TTF_TextEngine object or `null` on failure; call `SDL.GetError` for more information.

**Thread safety**

This function should be called on the thread that created the renderer.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.CreateRendererTextEngine(System.IntPtr)`

### `TTF.CreateRendererTextEngineWithProperties`

```csharp
public static IntPtr CreateRendererTextEngineWithProperties(uint props);
```

**SDL declaration**

extern SDL_DECLSPEC TTF_TextEngine * SDLCALL TTF_CreateRendererTextEngineWithProperties(SDL_PropertiesID props);

Create a text engine for drawing text on an SDL renderer, with the specified properties.

These are the supported properties:

- `TTF.Props.RendererTextEngineRenderer`: the renderer to use for creating textures and drawing text
- `TTF.Props.RendererTextEngineAtlasTextureSize`: the size of the texture atlas

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(UInt32 props.Name) | $directionuint | the properties to use. |

**Returns**

a TTF_TextEngine object or `null` on failure; call `SDL.GetError` for more information.

**Thread safety**

This function should be called on the thread that created the renderer.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.CreateRendererTextEngineWithProperties(System.UInt32)`

### `TTF.CreateSurfaceTextEngine`

```csharp
public static IntPtr CreateSurfaceTextEngine();
```

**SDL declaration**

extern SDL_DECLSPEC TTF_TextEngine * SDLCALL TTF_CreateSurfaceTextEngine(void);

Create a text engine for drawing text on SDL surfaces.

**Returns**

a TTF_TextEngine object or `null` on failure; call `SDL.GetError` for more information.

**Thread safety**

It is safe to call this function from any thread.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.CreateSurfaceTextEngine`

### `TTF.CreateText`

```csharp
public static IntPtr CreateText(IntPtr engine, IntPtr font, string text, UIntPtr length);
```

**SDL declaration**

extern SDL_DECLSPEC TTF_Text * SDLCALL TTF_CreateText(TTF_TextEngine *engine, TTF_Font *font, const char *text, size_t length);

Create a text object from UTF-8 text and a text engine.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr engine.Name) | $directionIntPtr | the text engine to use when creating the text object, may be `null`. |
| $(IntPtr font.Name) | $directionIntPtr | the font to render with. |
| $(System.String text.Name) | $directionstring | the text to use, in UTF-8 encoding. |
| $(UIntPtr length.Name) | $directionUIntPtr | the length of the text, in bytes, or 0 for `null` terminated text. |

**Returns**

a `TTF.TTFText` object or `null` on failure; call `SDL.GetError` for more information.

**Thread safety**

This function should be called on the thread that created the font and text engine.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.CreateText(System.IntPtr,System.IntPtr,System.String,System.UIntPtr)`

### `TTF.DeleteTextString`

```csharp
public static bool DeleteTextString(IntPtr text, int offset, int length);
```

**SDL declaration**

extern SDL_DECLSPEC bool SDLCALL TTF_DeleteTextString(TTF_Text *text, int offset, int length);

Delete UTF-8 text from a text object. This function may cause the internal text representation to be rebuilt.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr text.Name) | $directionIntPtr | the `TTF.TTFText` to modify. |
| $(Int32 offset.Name) | $directionint | the offset, in bytes, from the beginning of the string if >= 0, the offset from the end of the string if < 0. Note that this does not do UTF-8 validation, so you should only delete at UTF-8 sequence boundaries. |
| $(Int32 length.Name) | $directionint | the length of text to delete, in bytes, or -1 for the remainder of the string. |

**Returns**

`true` on success or `false` on failure; call `SDL.GetError` for more information.

**Thread safety**

This function should be called on the thread that created the text.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.DeleteTextString(System.IntPtr,System.Int32,System.Int32)`

### `TTF.DestroyGPUTextEngine`

```csharp
public static void DestroyGPUTextEngine(IntPtr engine);
```

**SDL declaration**

extern SDL_DECLSPEC void SDLCALL TTF_DestroyGPUTextEngine(TTF_TextEngine *engine);

Destroy a text engine created for drawing text with the SDL GPU API.

All text created by this engine should be destroyed before calling this function.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr engine.Name) | $directionIntPtr | a TTF_TextEngine object created with `TTF.CreateGPUTextEngine`. |

**Thread safety**

This function should be called on the thread that created the engine.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.DestroyGPUTextEngine(System.IntPtr)`

### `TTF.DestroyRendererTextEngine`

```csharp
public static void DestroyRendererTextEngine(IntPtr engine);
```

**SDL declaration**

extern SDL_DECLSPEC void SDLCALL TTF_DestroyRendererTextEngine(TTF_TextEngine *engine);

Destroy a text engine created for drawing text on an SDL renderer.

All text created by this engine should be destroyed before calling this function.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr engine.Name) | $directionIntPtr | a TTF_TextEngine object created with `TTF.CreateRendererTextEngine`. |

**Thread safety**

This function should be called on the thread that created the engine.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.DestroyRendererTextEngine(System.IntPtr)`

### `TTF.DestroySurfaceTextEngine`

```csharp
public static void DestroySurfaceTextEngine(IntPtr engine);
```

**SDL declaration**

extern SDL_DECLSPEC void SDLCALL TTF_DestroySurfaceTextEngine(TTF_TextEngine *engine);

Destroy a text engine created for drawing text on SDL surfaces.

All text created by this engine should be destroyed before calling this function.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr engine.Name) | $directionIntPtr | a TTF_TextEngine object created with `TTF.CreateSurfaceTextEngine`. |

**Thread safety**

This function should be called on the thread that created the engine.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.DestroySurfaceTextEngine(System.IntPtr)`

### `TTF.DestroyText`

```csharp
public static void DestroyText(IntPtr text);
```

**SDL declaration**

extern SDL_DECLSPEC void SDLCALL TTF_DestroyText(TTF_Text *text);

Destroy a text object created by a text engine.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr text.Name) | $directionIntPtr | the text to destroy. |

**Thread safety**

This function should be called on the thread that created the text.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.DestroyText(System.IntPtr)`

### `TTF.DrawRendererText`

```csharp
public static bool DrawRendererText(IntPtr text, float x, float y);
```

**SDL declaration**

extern SDL_DECLSPEC bool SDLCALL TTF_DrawRendererText(TTF_Text *text, float x, float y);

Draw text to an SDL renderer.

`text` must have been created using a TTF_TextEngine from `TTF.CreateRendererTextEngine`, and will draw using the renderer passed to that function.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr text.Name) | $directionIntPtr | the text to draw. |
| $(Single x.Name) | $directionfloat | the x coordinate in pixels, positive from the left edge towards the right. |
| $(Single y.Name) | $directionfloat | the y coordinate in pixels, positive from the top edge towards the bottom. |

**Returns**

`true` on success or `false` on failure; call `SDL.GetError` for more information.

**Thread safety**

This function should be called on the thread that created the text.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.DrawRendererText(System.IntPtr,System.Single,System.Single)`

### `TTF.DrawSurfaceText`

```csharp
public static bool DrawSurfaceText(IntPtr text, int x, int y, IntPtr surface);
```

**SDL declaration**

extern SDL_DECLSPEC bool SDLCALL TTF_DrawSurfaceText(TTF_Text *text, int x, int y, SDL_Surface *surface);

Draw text to an SDL surface.

`text` must have been created using a TTF_TextEngine from `TTF.CreateSurfaceTextEngine`.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr text.Name) | $directionIntPtr | the text to draw. |
| $(Int32 x.Name) | $directionint | the x coordinate in pixels, positive from the left edge towards the right. |
| $(Int32 y.Name) | $directionint | the y coordinate in pixels, positive from the top edge towards the bottom. |
| $(IntPtr surface.Name) | $directionIntPtr | the surface to draw on. |

**Returns**

`true` on success or `false` on failure; call `SDL.GetError` for more information.

**Thread safety**

This function should be called on the thread that created the text.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.DrawSurfaceText(System.IntPtr,System.Int32,System.Int32,System.IntPtr)`

### `TTF.FontHasGlyph`

```csharp
public static bool FontHasGlyph(IntPtr font, uint ch);
```

**SDL declaration**

extern SDL_DECLSPEC bool SDLCALL TTF_FontHasGlyph(TTF_Font *font, Uint32 ch);

Check whether a glyph is provided by the font for a UNICODE codepoint.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr font.Name) | $directionIntPtr | the font to query. |
| $(UInt32 ch.Name) | $directionuint | the codepoint to check. |

**Returns**

`true` if font provides a glyph for this character, `false` if not.

**Thread safety**

This function should be called on the thread that created the font.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.FontHasGlyph(System.IntPtr,System.UInt32)`

### `TTF.FontIsFixedWidth`

```csharp
public static bool FontIsFixedWidth(IntPtr font);
```

**SDL declaration**

extern SDL_DECLSPEC bool SDLCALL TTF_FontIsFixedWidth(const TTF_Font *font);

Query whether a font is fixed-width.

A "fixed-width" font means all glyphs are the same width across; a lowercase 'i' will be the same size across as a capital 'W', for example. This is common for terminals and text editors, and other apps that treat text as a grid. Most other things (WYSIWYG word processors, web pages, etc) are more likely to not be fixed-width in most cases.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr font.Name) | $directionIntPtr | the font to query. |

**Returns**

`true` if the font is fixed-width, `false` otherwise.

**Thread safety**

It is safe to call this function from any thread.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.FontIsFixedWidth(System.IntPtr)`

### `TTF.FontIsScalable`

```csharp
public static bool FontIsScalable(IntPtr font);
```

**SDL declaration**

extern SDL_DECLSPEC bool TTF_FontIsScalable(const TTF_Font *font);

Query whether a font is scalable or not.

Scalability lets us distinguish between outline and bitmap fonts.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr font.Name) | $directionIntPtr | the font to query. |

**Returns**

`true` if the font is scalable, `false` otherwise.

**Thread safety**

It is safe to call this function from any thread.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.FontIsScalable(System.IntPtr)`

### `TTF.GetFontAscent`

```csharp
public static int GetFontAscent(IntPtr font);
```

**SDL declaration**

extern SDL_DECLSPEC int SDLCALL TTF_GetFontAscent(const TTF_Font *font);

Query the offset from the baseline to the top of a font.

This is a positive value, relative to the baseline.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr font.Name) | $directionIntPtr | the font to query. |

**Returns**

the font's ascent.

**Thread safety**

It is safe to call this function from any thread.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.GetFontAscent(System.IntPtr)`

### `TTF.GetFontDescent`

```csharp
public static int GetFontDescent(IntPtr font);
```

**SDL declaration**

extern SDL_DECLSPEC int SDLCALL TTF_GetFontDescent(const TTF_Font *font);

Query the offset from the baseline to the bottom of a font.

This is a negative value, relative to the baseline.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr font.Name) | $directionIntPtr | the font to query. |

**Returns**

the font's descent.

**Thread safety**

It is safe to call this function from any thread.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.GetFontDescent(System.IntPtr)`

### `TTF.GetFontDirection`

```csharp
public static TTF.Direction GetFontDirection(IntPtr font);
```

**SDL declaration**

extern SDL_DECLSPEC TTF_Direction SDLCALL TTF_GetFontDirection(TTF_Font *font);

Get the direction to be used for text shaping by a font.

This defaults to `TTF.Direction.Invalid` if it hasn't been set.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr font.Name) | $directionIntPtr | the font to query. |

**Returns**

the direction to be used for text shaping.

**Thread safety**

This function should be called on the thread that created the font.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.GetFontDirection(System.IntPtr)`

### `TTF.GetFontDPI`

```csharp
public static bool GetFontDPI(IntPtr font, out int hdpi, out int vdpi);
```

**SDL declaration**

extern SDL_DECLSPEC bool SDLCALL TTF_GetFontDPI(TTF_Font *font, int *hdpi, int *vdpi);

Get font target resolutions, in dots per inch.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr font.Name) | $directionIntPtr | the font to query. |
| $(Int32& hdpi.Name) | $directionint | a pointer filled in with the target horizontal DPI. |
| $(Int32& vdpi.Name) | $directionint | a pointer filled in with the target vertical DPI. |

**Returns**

`true` on success or `false` on failure; call `SDL.GetError` for more information.

**Thread safety**

This function should be called on the thread that created the font.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.GetFontDPI(System.IntPtr,System.Int32@,System.Int32@)`

### `TTF.GetFontFamilyName`

```csharp
public static string GetFontFamilyName(IntPtr font);
```

**SDL declaration**

extern SDL_DECLSPEC const char * SDLCALL TTF_GetFontFamilyName(const TTF_Font *font);

Query a font's family name.

This string is dictated by the contents of the font file.

Note that the returned string is to internal storage, and should not be modified or free'd by the caller. The string becomes invalid, with the rest of the font, when `font` is handed to `TTF.CloseFont`.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr font.Name) | $directionIntPtr | the font to query. |

**Returns**

the font's family name.

**Thread safety**

It is safe to call this function from any thread.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.GetFontFamilyName(System.IntPtr)`

### `TTF.GetFontGeneration`

```csharp
public static uint GetFontGeneration(IntPtr font);
```

**SDL declaration**

extern SDL_DECLSPEC Uint32 SDLCALL TTF_GetFontGeneration(TTF_Font *font);

Get the font generation.

The generation is incremented each time font properties change that require rebuilding glyphs, such as style, size, etc.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr font.Name) | $directionIntPtr | the font to query. |

**Returns**

the font generation or 0 on failure; call `SDL.GetError` for more information.

**Thread safety**

This function should be called on the thread that created the font.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.GetFontGeneration(System.IntPtr)`

### `TTF.GetFontHeight`

```csharp
public static int GetFontHeight(IntPtr font);
```

**SDL declaration**

extern SDL_DECLSPEC int SDLCALL TTF_GetFontHeight(const TTF_Font *font);

Query the total height of a font.

This is usually equal to point size.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr font.Name) | $directionIntPtr | the font to query. |

**Returns**

the font's height.

**Thread safety**

It is safe to call this function from any thread.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.GetFontHeight(System.IntPtr)`

### `TTF.GetFontHinting`

```csharp
public static TTF.HintingFlags GetFontHinting(IntPtr font);
```

**SDL declaration**

extern SDL_DECLSPEC TTF_HintingFlags SDLCALL TTF_GetFontHinting(const TTF_Font *font);

Query a font's current FreeType hinter setting.

The hinter setting is a single value:

- `TTF.HintingFlags.Normal`
- `TTF.HintingFlags.Light`
- `TTF.HintingFlags.Mono`
- `TTF.HintingFlags.None`
- `TTF.HintingFlags.LightSubpixel` (available in SDL_ttf 3.0.0 and later)

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr font.Name) | $directionIntPtr | the font to query. |

**Returns**

the font's current hinter value.

**Thread safety**

It is safe to call this function from any thread.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.GetFontHinting(System.IntPtr)`

### `TTF.GetFontKerning`

```csharp
public static bool GetFontKerning(IntPtr font);
```

**SDL declaration**

extern SDL_DECLSPEC bool SDLCALL TTF_GetFontKerning(const TTF_Font *font);

Query whether or not kerning is enabled for a font.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr font.Name) | $directionIntPtr | the font to query. |

**Returns**

`true` if kerning is enabled, `false` otherwise.

**Thread safety**

It is safe to call this function from any thread.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.GetFontKerning(System.IntPtr)`

### `TTF.GetFontLineSkip`

```csharp
public static int GetFontLineSkip(IntPtr font);
```

**SDL declaration**

extern SDL_DECLSPEC int SDLCALL TTF_GetFontLineSkip(const TTF_Font *font);

Query the spacing between lines of text for a font.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr font.Name) | $directionIntPtr | the font to query. |

**Returns**

the font's recommended spacing.

**Thread safety**

It is safe to call this function from any thread.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.GetFontLineSkip(System.IntPtr)`

### `TTF.GetFontOutline`

```csharp
public static int GetFontOutline(IntPtr font);
```

**SDL declaration**

extern SDL_DECLSPEC int SDLCALL TTF_GetFontOutline(const TTF_Font *font);

Query a font's current outline.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr font.Name) | $directionIntPtr | the font to query. |

**Returns**

the font's current outline value.

**Thread safety**

It is safe to call this function from any thread.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.GetFontOutline(System.IntPtr)`

### `TTF.GetFontProperties`

```csharp
public static uint GetFontProperties(IntPtr font);
```

**SDL declaration**

extern SDL_DECLSPEC SDL_PropertiesID SDLCALL TTF_GetFontProperties(TTF_Font *font);

Get the properties associated with a font.

The following read-write properties are provided by SDL:

- `TTF.Props.FontOutlineLineCapNumber`: The FT_Stroker_LineCap value used when setting the font outline, defaults to `FT_STROKER_LINECAP_ROUND`.
- `TTF.Props.FontOutlineLineJoinNumber`: The FT_Stroker_LineJoin value used when setting the font outline, defaults to `FT_STROKER_LINEJOIN_ROUND`.
- `TTF.Props.FontOutlineMiterLimitNumber`: The FT_Fixed miter limit used when setting the font outline, defaults to 0.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr font.Name) | $directionIntPtr | the font to query. |

**Returns**

a valid property ID on success or 0 on failure; call `SDL.GetError` for more information.

**Thread safety**

It is safe to call this function from any thread.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.GetFontProperties(System.IntPtr)`

### `TTF.GetFontScript`

```csharp
public static uint GetFontScript(IntPtr font);
```

**SDL declaration**

extern SDL_DECLSPEC Uint32 SDLCALL TTF_GetFontScript(TTF_Font *font);

Get the script used for text shaping a font.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr font.Name) | $directionIntPtr | the font to query. |

**Returns**

an [ISO 15924 code](https://unicode.org/iso15924/iso15924-codes.html) or 0 if a script hasn't been set.

**Thread safety**

This function should be called on the thread that created the font.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.GetFontScript(System.IntPtr)`

### `TTF.GetFontSDF`

```csharp
public static bool GetFontSDF(IntPtr font);
```

**SDL declaration**

extern SDL_DECLSPEC bool TTF_GetFontSDF(const TTF_Font *font);

Query whether Signed Distance Field rendering is enabled for a font.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr font.Name) | $directionIntPtr | the font to query. |

**Returns**

`true` if enabled, `false` otherwise.

**Thread safety**

It is safe to call this function from any thread.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.GetFontSDF(System.IntPtr)`

### `TTF.GetFontSize`

```csharp
public static float GetFontSize(IntPtr font);
```

**SDL declaration**

extern SDL_DECLSPEC float SDLCALL TTF_GetFontSize(TTF_Font *font);

Get the size of a font.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr font.Name) | $directionIntPtr | the font to query. |

**Returns**

the size of the font, or 0.0f on failure; call `SDL.GetError` for more information.

**Thread safety**

This function should be called on the thread that created the font.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.GetFontSize(System.IntPtr)`

### `TTF.GetFontStyle`

```csharp
public static TTF.FontStyleFlags GetFontStyle(IntPtr font);
```

**SDL declaration**

extern SDL_DECLSPEC TTF_FontStyleFlags SDLCALL TTF_GetFontStyle(const TTF_Font *font);

Query a font's current style.

The font styles are a set of bit flags, OR'd together:

- `TTF.FontStyleFlags.Normal` (is zero)
- `TTF.FontStyleFlags.Bold`
- `TTF.FontStyleFlags.Italic`
- `TTF.FontStyleFlags.Underline`
- `TTF.FontStyleFlags.Strikethrough`

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr font.Name) | $directionIntPtr | the font to query. |

**Returns**

the current font style, as a set of bit flags.

**Thread safety**

It is safe to call this function from any thread.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.GetFontStyle(System.IntPtr)`

### `TTF.GetFontStyleName`

```csharp
public static string GetFontStyleName(IntPtr font);
```

**SDL declaration**

extern SDL_DECLSPEC const char * SDLCALL TTF_GetFontStyleName(const TTF_Font *font);

Query a font's style name.

This string is dictated by the contents of the font file.

Note that the returned string is to internal storage, and should not be modified or free'd by the caller. The string becomes invalid, with the rest of the font, when `font` is handed to `TTF.CloseFont`.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr font.Name) | $directionIntPtr | the font to query. |

**Returns**

the font's style name.

**Thread safety**

It is safe to call this function from any thread.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.GetFontStyleName(System.IntPtr)`

### `TTF.GetFontWeight`

```csharp
public static int GetFontWeight(in IntPtr font);
```

**SDL declaration**

extern SDL_DECLSPEC int SDLCALL TTF_GetFontWeight(const TTF_Font *font);

Query a font's weight, in terms of the lightness/heaviness of the strokes.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr& font.Name) | $directionIntPtr | the font to query. |

**Returns**

the font's current weight.

**Thread safety**

This function should be called on the thread that created the font.

**Since:** This function is available since SDL_ttf 3.2.2.

**XML member id:** `M:SDL3.TTF.GetFontWeight(System.IntPtr@)`

### `TTF.GetFontWrapAlignment`

```csharp
public static TTF.HorizontalAlignment GetFontWrapAlignment(IntPtr font);
```

**SDL declaration**

extern SDL_DECLSPEC TTF_HorizontalAlignment SDLCALL TTF_GetFontWrapAlignment(const TTF_Font *font);

Query a font's current wrap alignment option.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr font.Name) | $directionIntPtr | the font to query. |

**Returns**

the font's current wrap alignment option.

**Thread safety**

It is safe to call this function from any thread.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.GetFontWrapAlignment(System.IntPtr)`

### `TTF.GetFreeTypeVersion`

```csharp
public static void GetFreeTypeVersion(out int major, out int minor, out int patch);
```

**SDL declaration**

extern SDL_DECLSPEC void SDLCALL TTF_GetFreeTypeVersion(int *major, int *minor, int *patch);

Query the version of the FreeType library in use.

`TTF.Init` should be called before calling this function.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(Int32& major.Name) | $directionint | to be filled in with the major version number. Can be `null`. |
| $(Int32& minor.Name) | $directionint | to be filled in with the minor version number. Can be `null`.. |
| $(Int32& patch.Name) | $directionint | to be filled in with the param version number. Can be `null`.. |

**Thread safety**

It is safe to call this function from any thread.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.GetFreeTypeVersion(System.Int32@,System.Int32@,System.Int32@)`

### `TTF.GetGlyphImage`

```csharp
public static IntPtr GetGlyphImage(IntPtr font, uint ch, IntPtr imageType);
```

**SDL declaration**

extern SDL_DECLSPEC SDL_Surface * SDLCALL TTF_GetGlyphImage(TTF_Font *font, Uint32 ch, TTF_ImageType *image_type);

Get the pixel image for a UNICODE codepoint.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr font.Name) | $directionIntPtr | the font to query. |
| $(UInt32 ch.Name) | $directionuint | the codepoint to check. |
| $(IntPtr imageType.Name) | $directionIntPtr | a pointer filled in with the glyph image type, may be `null`. |

**Returns**

an `SDL.Surface` containing the glyph, or `null` on failure; call `SDL.GetError` for more information.

**Thread safety**

This function should be called on the thread that created the font.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.GetGlyphImage(System.IntPtr,System.UInt32,System.IntPtr)`

### `TTF.GetGlyphImage`

```csharp
public static IntPtr GetGlyphImage(IntPtr font, uint ch, out TTF.ImageType imageType);
```

**SDL declaration**

extern SDL_DECLSPEC SDL_Surface * SDLCALL TTF_GetGlyphImage(TTF_Font *font, Uint32 ch, TTF_ImageType *image_type);

Get the pixel image for a UNICODE codepoint.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr font.Name) | $directionIntPtr | the font to query. |
| $(UInt32 ch.Name) | $directionuint | the codepoint to check. |
| $(ImageType& imageType.Name) | $directionTTF.ImageType | a pointer filled in with the glyph image type, may be `null`. |

**Returns**

an `SDL.Surface` containing the glyph, or `null` on failure; call `SDL.GetError` for more information.

**Thread safety**

This function should be called on the thread that created the font.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.GetGlyphImage(System.IntPtr,System.UInt32,SDL3.TTF.ImageType@)`

### `TTF.GetGlyphImageForIndex`

```csharp
public static IntPtr GetGlyphImageForIndex(IntPtr font, uint glyphIndex, IntPtr imageType);
```

**SDL declaration**

extern SDL_DECLSPEC SDL_Surface * SDLCALL TTF_GetGlyphImageForIndex(TTF_Font *font, Uint32 glyph_index, TTF_ImageType *image_type);

Get the pixel image for a character index.

This is useful for text engine implementations, which can call this with the `glyphIndex` in a TTF_CopyOperation

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr font.Name) | $directionIntPtr | the font to query. |
| $(UInt32 glyphIndex.Name) | $directionuint | the index of the glyph to return. |
| $(IntPtr imageType.Name) | $directionIntPtr | a pointer filled in with the glyph image type, may be `null`. |

**Returns**

an `SDL.Surface` containing the glyph, or `null` on failure; call `SDL.GetError` for more information.

**Thread safety**

This function should be called on the thread that created the font.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.GetGlyphImageForIndex(System.IntPtr,System.UInt32,System.IntPtr)`

### `TTF.GetGlyphImageForIndex`

```csharp
public static IntPtr GetGlyphImageForIndex(IntPtr font, uint glyphIndex, out TTF.ImageType imageType);
```

**SDL declaration**

extern SDL_DECLSPEC SDL_Surface * SDLCALL TTF_GetGlyphImageForIndex(TTF_Font *font, Uint32 glyph_index, TTF_ImageType *image_type);

Get the pixel image for a character index.

This is useful for text engine implementations, which can call this with the `glyphIndex` in a TTF_CopyOperation

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr font.Name) | $directionIntPtr | the font to query. |
| $(UInt32 glyphIndex.Name) | $directionuint | the index of the glyph to return. |
| $(ImageType& imageType.Name) | $directionTTF.ImageType | a pointer filled in with the glyph image type, may be `null`. |

**Returns**

an `SDL.Surface` containing the glyph, or `null` on failure; call `SDL.GetError` for more information.

**Thread safety**

This function should be called on the thread that created the font.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.GetGlyphImageForIndex(System.IntPtr,System.UInt32,SDL3.TTF.ImageType@)`

### `TTF.GetGlyphKerning`

```csharp
public static bool GetGlyphKerning(IntPtr font, uint previousCh, uint ch, out int kerning);
```

**SDL declaration**

extern SDL_DECLSPEC bool TTF_GetGlyphKerning(TTF_Font *font, Uint32 previous_ch, Uint32 ch, int *kerning);

Query the kerning size between the glyphs of two UNICODE codepoints.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr font.Name) | $directionIntPtr | the font to query. |
| $(UInt32 previousCh.Name) | $directionuint | the previous codepoint. |
| $(UInt32 ch.Name) | $directionuint | the current codepoint. |
| $(Int32& kerning.Name) | $directionint | a pointer filled in with the kerning size between the two glyphs, in pixels, may be `null`. |

**Returns**

`true` on success or `false` on failure; call `SDL.GetError` for more information.

**Thread safety**

This function should be called on the thread that created the font.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.GetGlyphKerning(System.IntPtr,System.UInt32,System.UInt32,System.Int32@)`

### `TTF.GetGlyphMetrics`

```csharp
public static bool GetGlyphMetrics(IntPtr font, uint ch, out int minx, out int maxx, out int miny, out int maxy, out int advance);
```

**SDL declaration**

extern SDL_DECLSPEC bool SDLCALL TTF_GetGlyphMetrics(TTF_Font *font, Uint32 ch, int *minx, int *maxx, int *miny, int *maxy, int *advance);

Query the metrics (dimensions) of a font's glyph for a UNICODE codepoint.

To understand what these metrics mean, here is a useful link:

https://freetype.sourceforge.net/freetype2/docs/tutorial/step2.html

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr font.Name) | $directionIntPtr | the font to query. |
| $(UInt32 ch.Name) | $directionuint | the codepoint to check. |
| $(Int32& minx.Name) | $directionint | a pointer filled in with the minimum x coordinate of the glyph from the left edge of its bounding box. This value may be negative. |
| $(Int32& maxx.Name) | $directionint | a pointer filled in with the maximum x coordinate of the glyph from the left edge of its bounding box. |
| $(Int32& miny.Name) | $directionint | a pointer filled in with the minimum y coordinate of the glyph from the bottom edge of its bounding box. This value may be negative. |
| $(Int32& maxy.Name) | $directionint | a pointer filled in with the maximum y coordinate of the glyph from the bottom edge of its bounding box. |
| $(Int32& advance.Name) | $directionint | a pointer filled in with the distance to the next glyph from the left edge of this glyph's bounding box. |

**Returns**

`true` on success or `false` on failure; call `SDL.GetError` for more information.

**Thread safety**

This function should be called on the thread that created the font.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.GetGlyphMetrics(System.IntPtr,System.UInt32,System.Int32@,System.Int32@,System.Int32@,System.Int32@,System.Int32@)`

### `TTF.GetGlyphScript`

```csharp
public static uint GetGlyphScript(uint ch);
```

**SDL declaration**

extern SDL_DECLSPEC Uint32 SDLCALL TTF_GetGlyphScript(Uint32 ch);

Get the script used by a 32-bit codepoint.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(UInt32 ch.Name) | $directionuint | the character code to check. |

**Returns**

an [ISO 15924 code](https://unicode.org/iso15924/iso15924-codes.html) on success, or 0 on failure; call `SDL.GetError` for more information.

**Thread safety**

This function should be called on the thread that created the font.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.GetGlyphScript(System.UInt32)`

### `TTF.GetGPUTextDrawData`

```csharp
public static IntPtr GetGPUTextDrawData(IntPtr text);
```

**SDL declaration**

extern SDL_DECLSPEC TTF_GPUAtlasDrawSequence * SDLCALL TTF_GetGPUTextDrawData(TTF_Text *text);

Get the geometry data needed for drawing the text.

`text` must have been created using a TTF_TextEngine from `TTF.CreateGPUTextEngine`.

The positive X-axis is taken towards the right and the positive Y-axis is taken upwards for both the vertex and the texture coordinates, i.e, it follows the same convention used by the SDL_GPU API. If you want to use a different coordinate system you will need to transform the vertices yourself.

If the text looks blocky use linear filtering.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr text.Name) | $directionIntPtr | the text to draw. |

**Returns**

a `null` terminated linked list of `TTF.GPUAtlasDrawSequence` objects or `null` if the passed text is empty or in case of failure; call `SDL.GetError` for more information.

**Thread safety**

This function should be called on the thread that created the text.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.GetGPUTextDrawData(System.IntPtr)`

### `TTF.GetGPUTextEngineWinding`

```csharp
public static TTF.GPUTextEngineWinding GetGPUTextEngineWinding(IntPtr engine);
```

**SDL declaration**

extern SDL_DECLSPEC TTF_GPUTextEngineWinding SDLCALL TTF_GetGPUTextEngineWinding(const TTF_TextEngine *engine);

Get the winding order of the vertices returned by `TTF.GetGPUTextDrawData` for a particular GPU text engine

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr engine.Name) | $directionIntPtr | a TTF_TextEngine object created with `TTF.CreateGPUTextEngine`. |

**Returns**

the winding order used by the GPU text engine or `TTF.GPUTextEngineWinding.Invalid` in case of error.

**Thread safety**

This function should be called on the thread that created the engine.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.GetGPUTextEngineWinding(System.IntPtr)`

### `TTF.GetHarfBuzzVersion`

```csharp
public static void GetHarfBuzzVersion(out int major, out int minor, out int patch);
```

**SDL declaration**

extern SDL_DECLSPEC void SDLCALL TTF_GetHarfBuzzVersion(int *major, int *minor, int *patch);

Query the version of the HarfBuzz library in use.

If HarfBuzz is not available, the version reported is 0.0.0.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(Int32& major.Name) | $directionint | to be filled in with the major version number. Can be `null`. |
| $(Int32& minor.Name) | $directionint | to be filled in with the minor version number. Can be `null`.. |
| $(Int32& patch.Name) | $directionint | to be filled in with the param version number. Can be `null`.. |

**Thread safety**

It is safe to call this function from any thread.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.GetHarfBuzzVersion(System.Int32@,System.Int32@,System.Int32@)`

### `TTF.GetNextTextSubString`

```csharp
public static bool GetNextTextSubString(IntPtr text, in TTF.SubString substring, out TTF.SubString next);
```

**SDL declaration**

extern SDL_DECLSPEC bool SDLCALL TTF_GetNextTextSubString(TTF_Text *text, const TTF_SubString *substring, TTF_SubString *next);

Get the next substring in a text object

If called at the end of the text, this will return a zero length substring with the `TTF.SubStringFlags.TextEnd` flag set.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr text.Name) | $directionIntPtr | the TTF_Text to query. |
| $(SubString& substring.Name) | $directionTTF.SubString | the `TTF.SubString` to query. |
| $(SubString& next.Name) | $directionTTF.SubString | a pointer filled in with the next substring. |

**Returns**

`true` on success or `false` on failure; call `SDL.GetError` for more information.

**Thread safety**

This function should be called on the thread that created the text.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.GetNextTextSubString(System.IntPtr,SDL3.TTF.SubString@,SDL3.TTF.SubString@)`

### `TTF.GetNumFontFaces`

```csharp
public static int GetNumFontFaces(IntPtr font);
```

**SDL declaration**

extern SDL_DECLSPEC int SDLCALL TTF_GetNumFontFaces(const TTF_Font *font);

Query the number of faces of a font.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr font.Name) | $directionIntPtr | the font to query. |

**Returns**

the number of FreeType font faces.

**Thread safety**

It is safe to call this function from any thread.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.GetNumFontFaces(System.IntPtr)`

### `TTF.GetPreviousTextSubString`

```csharp
public static bool GetPreviousTextSubString(IntPtr text, in TTF.SubString substring, out TTF.SubString previous);
```

**SDL declaration**

extern SDL_DECLSPEC bool SDLCALL TTF_GetPreviousTextSubString(TTF_Text *text, const TTF_SubString *substring, TTF_SubString *previous);

Get the previous substring in a text object

If called at the start of the text, this will return a zero length substring with the `TTF.SubStringFlags.TextStart` flag set.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr text.Name) | $directionIntPtr | the TTF_Text to query. |
| $(SubString& substring.Name) | $directionTTF.SubString | the `TTF.SubString` to query. |
| $(SubString& previous.Name) | $directionTTF.SubString | `true` on success or `false` on failure; call `SDL.GetError` for more information. |

**Thread safety**

This function should be called on the thread that created the text.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.GetPreviousTextSubString(System.IntPtr,SDL3.TTF.SubString@,SDL3.TTF.SubString@)`

### `TTF.GetStringSize`

```csharp
public static bool GetStringSize(IntPtr font, byte* text, UIntPtr length, out int w, out int h);
```

**SDL declaration**

extern SDL_DECLSPEC bool SDLCALL TTF_GetStringSize(TTF_Font *font, const char *text, size_t length, int *w, int *h);

Calculate the dimensions of a rendered string of UTF-8 text.

This will report the width and height, in pixels, of the space that the specified string will take to fully render.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr font.Name) | $directionIntPtr | the font to query. |
| $(Byte* text.Name) | $directionbyte* | text to calculate, in UTF-8 encoding. |
| $(UIntPtr length.Name) | $directionUIntPtr | the length of the text, in bytes, or 0 for `null` terminated text. |
| $(Int32& w.Name) | $directionint | will be filled with width, in pixels, on return. |
| $(Int32& h.Name) | $directionint | will be filled with height, in pixels, on return. |

**Returns**

`true` on success or `false` on failure; call `SDL.GetError` for more information.

**Thread safety**

This function should be called on the thread that created the font.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.GetStringSize(System.IntPtr,System.Byte*,System.UIntPtr,System.Int32@,System.Int32@)`

### `TTF.GetStringSize`

```csharp
public static bool GetStringSize(IntPtr font, IntPtr text, UIntPtr length, out int w, out int h);
```

**SDL declaration**

extern SDL_DECLSPEC bool SDLCALL TTF_GetStringSize(TTF_Font *font, const char *text, size_t length, int *w, int *h);

Calculate the dimensions of a rendered string of UTF-8 text.

This will report the width and height, in pixels, of the space that the specified string will take to fully render.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr font.Name) | $directionIntPtr | the font to query. |
| $(IntPtr text.Name) | $directionIntPtr | text to calculate, in UTF-8 encoding. |
| $(UIntPtr length.Name) | $directionUIntPtr | the length of the text, in bytes, or 0 for `null` terminated text. |
| $(Int32& w.Name) | $directionint | will be filled with width, in pixels, on return. |
| $(Int32& h.Name) | $directionint | will be filled with height, in pixels, on return. |

**Returns**

`true` on success or `false` on failure; call `SDL.GetError` for more information.

**Thread safety**

This function should be called on the thread that created the font.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.GetStringSize(System.IntPtr,System.IntPtr,System.UIntPtr,System.Int32@,System.Int32@)`

### `TTF.GetStringSize`

```csharp
public static bool GetStringSize(IntPtr font, string text, UIntPtr length, out int w, out int h);
```

**SDL declaration**

extern SDL_DECLSPEC bool SDLCALL TTF_GetStringSize(TTF_Font *font, const char *text, size_t length, int *w, int *h);

Calculate the dimensions of a rendered string of UTF-8 text.

This will report the width and height, in pixels, of the space that the specified string will take to fully render.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr font.Name) | $directionIntPtr | the font to query. |
| $(System.String text.Name) | $directionstring | text to calculate, in UTF-8 encoding. |
| $(UIntPtr length.Name) | $directionUIntPtr | the length of the text, in bytes, or 0 for `null` terminated text. |
| $(Int32& w.Name) | $directionint | will be filled with width, in pixels, on return. |
| $(Int32& h.Name) | $directionint | will be filled with height, in pixels, on return. |

**Returns**

`true` on success or `false` on failure; call `SDL.GetError` for more information.

**Thread safety**

This function should be called on the thread that created the font.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.GetStringSize(System.IntPtr,System.String,System.UIntPtr,System.Int32@,System.Int32@)`

### `TTF.GetStringSizeWrapped`

```csharp
public static bool GetStringSizeWrapped(IntPtr font, string text, UIntPtr length, int wrapWidth, out int w, out int h);
```

**SDL declaration**

extern SDL_DECLSPEC bool SDLCALL TTF_GetStringSizeWrapped(TTF_Font *font, const char *text, size_t length, int wrap_width, int *w, int *h);

Calculate the dimensions of a rendered string of UTF-8 text.

This will report the width and height, in pixels, of the space that the specified string will take to fully render.

Text is wrapped to multiple lines on line endings and on word boundaries if it extends beyond `wrapWidth` in pixels.

If wrap_width is 0, this function will only wrap on newline characters.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr font.Name) | $directionIntPtr | the font to query. |
| $(System.String text.Name) | $directionstring | text to calculate, in UTF-8 encoding. |
| $(UIntPtr length.Name) | $directionUIntPtr | the length of the text, in bytes, or 0 for `null` terminated text. |
| $(Int32 wrapWidth.Name) | $directionint | the maximum width or 0 to wrap on newline characters. |
| $(Int32& w.Name) | $directionint | will be filled with width, in pixels, on return. |
| $(Int32& h.Name) | $directionint | will be filled with height, in pixels, on return. |

**Returns**

`true` on success or `false` on failure; call `SDL.GetError` for more information.

**Thread safety**

This function should be called on the thread that created the font.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.GetStringSizeWrapped(System.IntPtr,System.String,System.UIntPtr,System.Int32,System.Int32@,System.Int32@)`

### `TTF.GetTextColor`

```csharp
public static bool GetTextColor(IntPtr text, out byte r, out byte g, out byte b, out byte a);
```

**SDL declaration**

extern SDL_DECLSPEC bool SDLCALL TTF_GetTextColor(TTF_Text *text, Uint8 *r, Uint8 *g, Uint8 *b, Uint8 *a);

Get the color of a text object.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr text.Name) | $directionIntPtr | the `TTF.TTFText` to query. |
| $(Byte& r.Name) | $directionbyte | a pointer filled in with the red color value in the range of 0-255, may be `null`. |
| $(Byte& g.Name) | $directionbyte | a pointer filled in with the green color value in the range of 0-255, may be `null`. |
| $(Byte& b.Name) | $directionbyte | a pointer filled in with the blue color value in the range of 0-255, may be `null`. |
| $(Byte& a.Name) | $directionbyte | a pointer filled in with the alpha value in the range of 0-255, may be `null`. |

**Returns**

`true` on success or `false` on failure; call `SDL.GetError` for more information.

**Thread safety**

This function should be called on the thread that created the text.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.GetTextColor(System.IntPtr,System.Byte@,System.Byte@,System.Byte@,System.Byte@)`

### `TTF.GetTextColorFloat`

```csharp
public static bool GetTextColorFloat(IntPtr text, out float r, out float g, out float b, out float a);
```

**SDL declaration**

extern SDL_DECLSPEC bool SDLCALL TTF_GetTextColorFloat(TTF_Text *text, float *r, float *g, float *b, float *a);

Get the color of a text object.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr text.Name) | $directionIntPtr | the `TTF.TTFText` to query. |
| $(Single& r.Name) | $directionfloat | a pointer filled in with the red color value, normally in the range of 0-1, may be `null`. |
| $(Single& g.Name) | $directionfloat | a pointer filled in with the green color value, normally in the range of 0-1, may be `null`. |
| $(Single& b.Name) | $directionfloat | a pointer filled in with the blue color value, normally in the range of 0-1, may be `null`. |
| $(Single& a.Name) | $directionfloat | a pointer filled in with the alpha value in the range of 0-1, may be `null`. |

**Returns**

`true` on success or `false` on failure; call `SDL.GetError` for more information.

**Thread safety**

This function should be called on the thread that created the text.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.GetTextColorFloat(System.IntPtr,System.Single@,System.Single@,System.Single@,System.Single@)`

### `TTF.GetTextDirection`

```csharp
public static TTF.Direction GetTextDirection(IntPtr text);
```

**SDL declaration**

extern SDL_DECLSPEC TTF_Direction SDLCALL TTF_GetTextDirection(TTF_Text *text);

Get the direction to be used for text shaping a text object.

This defaults to the direction of the font used by the text object.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr text.Name) | $directionIntPtr | the text to query. |

**Returns**

the direction to be used for text shaping.

**Thread safety**

This function should be called on the thread that created the text.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.GetTextDirection(System.IntPtr)`

### `TTF.GetTextEngine`

```csharp
public static IntPtr GetTextEngine(IntPtr text);
```

**SDL declaration**

extern SDL_DECLSPEC TTF_TextEngine * SDLCALL TTF_GetTextEngine(TTF_Text *text);

Get the text engine used by a text object.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr text.Name) | $directionIntPtr | the `TTF.TTFText` to query. |

**Returns**

the TTF_TextEngine used by the text on success or `null` on failure; call `SDL.GetError` for more information.

**Thread safety**

This function should be called on the thread that created the text.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.GetTextEngine(System.IntPtr)`

### `TTF.GetTextFont`

```csharp
public static IntPtr GetTextFont(IntPtr text);
```

**SDL declaration**

extern SDL_DECLSPEC TTF_Font * SDLCALL TTF_GetTextFont(TTF_Text *text);

Get the font used by a text object.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr text.Name) | $directionIntPtr | the `TTF.TTFText` to query. |

**Returns**

the TTF_Font used by the text on success or `null` on failure; call `SDL.GetError` for more information.

**Thread safety**

This function should be called on the thread that created the text.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.GetTextFont(System.IntPtr)`

### `TTF.GetTextPosition`

```csharp
public static bool GetTextPosition(IntPtr text, out int x, out int y);
```

**SDL declaration**

extern SDL_DECLSPEC bool SDLCALL TTF_GetTextPosition(TTF_Text *text, int *x, int *y);

Get the position of a text object.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr text.Name) | $directionIntPtr | the `TTF.TTFText` to query. |
| $(Int32& x.Name) | $directionint | a pointer filled in with the x offset of the upper left corner of this text in pixels, may be `null`. |
| $(Int32& y.Name) | $directionint | a pointer filled in with the y offset of the upper left corner of this text in pixels, may be `null`. |

**Returns**

`true` on success or `false` on failure; call `SDL.GetError` for more information.

**Thread safety**

This function should be called on the thread that created the text.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.GetTextPosition(System.IntPtr,System.Int32@,System.Int32@)`

### `TTF.GetTextProperties`

```csharp
public static uint GetTextProperties(IntPtr text);
```

**SDL declaration**

extern SDL_DECLSPEC SDL_PropertiesID SDLCALL TTF_GetTextProperties(TTF_Text *text);

Get the properties associated with a text object.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr text.Name) | $directionIntPtr | the `TTF.TTFText` to query. |

**Returns**

a valid property ID on success or 0 on failure; call `SDL.GetError` for more information.

**Thread safety**

This function should be called on the thread that created the text.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.GetTextProperties(System.IntPtr)`

### `TTF.GetTextScript`

```csharp
public static uint GetTextScript(IntPtr text);
```

**SDL declaration**

extern SDL_DECLSPEC Uint32 SDLCALL TTF_GetTextScript(TTF_Text *text);

Get the script used for text shaping a text object.

This defaults to the script of the font used by the text object.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr text.Name) | $directionIntPtr | the text to query. |

**Returns**

an [ISO 15924 code](https://unicode.org/iso15924/iso15924-codes.html) or 0 if a script hasn't been set on either the text object or the font.

**Thread safety**

This function should be called on the thread that created the text.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.GetTextScript(System.IntPtr)`

### `TTF.GetTextSize`

```csharp
public static bool GetTextSize(IntPtr text, out int w, out int h);
```

**SDL declaration**

extern SDL_DECLSPEC bool SDLCALL TTF_GetTextSize(TTF_Text *text, int *w, int *h);

Get the size of a text object.

The size of the text may change when the font or font style and size change.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr text.Name) | $directionIntPtr | the `TTF.TTFText` to query. |
| $(Int32& w.Name) | $directionint | a pointer filled in with the width of the text, in pixels, may be `null`. |
| $(Int32& h.Name) | $directionint | a pointer filled in with the height of the text, in pixels, may be `null`. |

**Returns**

`true` on success or `false` on failure; call `SDL.GetError` for more information.

**Thread safety**

This function should be called on the thread that created the text.

**Since:** his function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.GetTextSize(System.IntPtr,System.Int32@,System.Int32@)`

### `TTF.GetTextSubString`

```csharp
public static bool GetTextSubString(IntPtr text, int offset, out TTF.SubString substring);
```

**SDL declaration**

extern SDL_DECLSPEC bool SDLCALL TTF_GetTextSubString(TTF_Text *text, int offset, TTF_SubString *substring);

Get the substring of a text object that surrounds a text offset.

If `offset` is less than 0, this will return a zero length substring at the beginning of the text with the `TTF.SubStringFlags.TextStart` flag set. If `offset` is greater than or equal to the length of the text string, this will return a zero length substring at the end of the text with the `TTF.SubStringFlags.TextEnd` flag set.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr text.Name) | $directionIntPtr | the `TTF.TTFText` to query. |
| $(Int32 offset.Name) | $directionint | a byte offset into the text string. |
| $(SubString& substring.Name) | $directionTTF.SubString | a pointer filled in with the substring containing the offset. |

**Returns**

`true` on success or `false` on failure; call `SDL.GetError` for more information.

**Thread safety**

This function should be called on the thread that created the text.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.GetTextSubString(System.IntPtr,System.Int32,SDL3.TTF.SubString@)`

### `TTF.GetTextSubStringForLine`

```csharp
public static bool GetTextSubStringForLine(IntPtr text, int line, out TTF.SubString substring);
```

**SDL declaration**

extern SDL_DECLSPEC bool SDLCALL TTF_GetTextSubStringForLine(TTF_Text *text, int line, TTF_SubString *substring);

Get the substring of a text object that contains the given line.

If `line` is less than 0, this will return a zero length substring at the beginning of the text with the `TTF.SubStringFlags.TextStart` flag set. If `line` is greater than or equal to `Text.NumLines` this will return a zero length substring at the end of the text with the `TTF.SubStringFlags.TextEnd` flag set.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr text.Name) | $directionIntPtr | the `TTF.TTFText` to query. |
| $(Int32 line.Name) | $directionint | a zero-based line index, in the range [0 .. Text.NumLines-1]. |
| $(SubString& substring.Name) | $directionTTF.SubString | a pointer filled in with the substring containing the offset. |

**Returns**

`true` on success or `false` on failure; call `SDL.GetError` for more information.

**Thread safety**

This function should be called on the thread that created the text.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.GetTextSubStringForLine(System.IntPtr,System.Int32,SDL3.TTF.SubString@)`

### `TTF.GetTextSubStringForPoint`

```csharp
public static bool GetTextSubStringForPoint(IntPtr text, int x, int y, out TTF.SubString substring);
```

**SDL declaration**

extern SDL_DECLSPEC bool SDLCALL TTF_GetTextSubStringForPoint(TTF_Text *text, int x, int y, TTF_SubString *substring);

Get the portion of a text string that is closest to a point.

This will return the closest substring of text to the given point.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr text.Name) | $directionIntPtr | the `TTF.TTFText` to query. |
| $(Int32 x.Name) | $directionint | the x coordinate relative to the left side of the text, may be outside the bounds of the text area. |
| $(Int32 y.Name) | $directionint | the y coordinate relative to the top side of the text, may be outside the bounds of the text area. |
| $(SubString& substring.Name) | $directionTTF.SubString | a pointer filled in with the closest substring of text to the given point. |

**Returns**

`true` on success or `false` on failure; call `SDL.GetError` for more information.

**Thread safety**

This function should be called on the thread that created the text.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.GetTextSubStringForPoint(System.IntPtr,System.Int32,System.Int32,SDL3.TTF.SubString@)`

### `TTF.GetTextSubStringsForRange`

```csharp
public static TTF.SubString[] GetTextSubStringsForRange(IntPtr text, int offset, int length, out int count);
```

**SDL declaration**

extern SDL_DECLSPEC TTF_SubString ** SDLCALL TTF_GetTextSubStringsForRange(TTF_Text *text, int offset, int length, int *count);

Get the substrings of a text object that contain a range of text.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr text.Name) | $directionIntPtr | the `TTF.TTFText` to query. |
| $(Int32 offset.Name) | $directionint | a byte offset into the text string. |
| $(Int32 length.Name) | $directionint | the length of the range being queried, in bytes, or -1 for the remainder of the string. |
| $(Int32& count.Name) | $directionint | a pointer filled in with the number of substrings returned, may be `null`. |

**Returns**

a `null` terminated array of substring pointers or `null` on failure; call `SDL.GetError` for more information. This is a single allocation that should be freed with `SDL.Free` when it is no longer needed.

**XML member id:** `M:SDL3.TTF.GetTextSubStringsForRange(System.IntPtr,System.Int32,System.Int32,System.Int32@)`

### `TTF.GetTextWrapWidth`

```csharp
public static bool GetTextWrapWidth(IntPtr text, out int wrapWidth);
```

**SDL declaration**

extern SDL_DECLSPEC bool SDLCALL TTF_GetTextWrapWidth(TTF_Text *text, int *wrap_width);

Get whether wrapping is enabled on a text object.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr text.Name) | $directionIntPtr | the `TTF.TTFText` to query. |
| $(Int32& wrapWidth.Name) | $directionint | a pointer filled in with the maximum width in pixels or 0 if the text is being wrapped on newline characters. |

**Returns**

`true` on success or `false` on failure; call `SDL.GetError` for more information.

**Thread safety**

This function should be called on the thread that created the text.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.GetTextWrapWidth(System.IntPtr,System.Int32@)`

### `TTF.Init`

```csharp
public static bool Init();
```

**SDL declaration**

extern SDL_DECLSPEC bool SDLCALL TTF_Init(void);

Initialize SDL_ttf.

You must successfully call this function before it is safe to call any other function in this library.

It is safe to call this more than once, and each successful `TTF.Init` call should be paired with a matching `TTF.Quit` call.

**Returns**

>`true` on success or `false` on failure; call `SDL.GetError` for more information.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.Init`

### `TTF.InsertTextString`

```csharp
public static bool InsertTextString(IntPtr text, int offset, string string, UIntPtr length);
```

**SDL declaration**

extern SDL_DECLSPEC bool SDLCALL TTF_InsertTextString(TTF_Text *text, int offset, const char *string, size_t length);

Insert UTF-8 text into a text object. This function may cause the internal text representation to be rebuilt.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr text.Name) | $directionIntPtr | the `TTF.TTFText` to modify. |
| $(Int32 offset.Name) | $directionint | the offset, in bytes, from the beginning of the string if >= 0, the offset from the end of the string if < 0. Note that this does not do UTF-8 validation, so you should only insert at UTF-8 sequence boundaries. |
| $(System.String string.Name) | $directionstring | the UTF-8 text to insert. |
| $(UIntPtr length.Name) | $directionUIntPtr | the length of the text, in bytes, or 0 for `null` terminated text. |

**Returns**

`true` on success or `false` on failure; call `SDL.GetError` for more information.

**Thread safety**

This function should be called on the thread that created the text.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.InsertTextString(System.IntPtr,System.Int32,System.String,System.UIntPtr)`

### `TTF.MeasureString`

```csharp
public static bool MeasureString(IntPtr font, string text, UIntPtr length, int maxWidth, out int measuredWidth, out ulong measuredLength);
```

**SDL declaration**

extern SDL_DECLSPEC bool SDLCALL TTF_MeasureString(TTF_Font *font, const char *text, size_t length, int max_width, int *measured_width, size_t *measured_length);

Calculate how much of a UTF-8 string will fit in a given width.

This reports the number of characters that can be rendered before reaching `maxWidth`.

This does not need to render the string to do this calculation.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr font.Name) | $directionIntPtr | the font to query. |
| $(System.String text.Name) | $directionstring | text to calculate, in UTF-8 encoding. |
| $(UIntPtr length.Name) | $directionUIntPtr | the length of the text, in bytes, or 0 for `null` terminated text. |
| $(Int32 maxWidth.Name) | $directionint | maximum width, in pixels, available for the string, or 0 for unbounded width. |
| $(Int32& measuredWidth.Name) | $directionint | a pointer filled in with the width, in pixels, of the string that will fit, may be `null`. |
| $(UInt64& measuredLength.Name) | $directionulong | a pointer filled in with the length, in bytes, of the string that will fit, may be `null`. |

**Returns**

`true` on success or `false` on failure; call `SDL.GetError` for more information.

**Thread safety**

This function should be called on the thread that created the font.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.MeasureString(System.IntPtr,System.String,System.UIntPtr,System.Int32,System.Int32@,System.UInt64@)`

### `TTF.OpenFont`

```csharp
public static IntPtr OpenFont(string file, float ptsize);
```

**SDL declaration**

extern SDL_DECLSPEC TTF_Font * SDLCALL TTF_OpenFont(const char *file, float ptsize);

Create a font from a file, using a specified point size.

Some .fon fonts will have several sizes embedded in the file, so the point size becomes the index of choosing which size. If the value is too high, the last indexed size will be the default.

When done with the returned TTF_Font, use `TTF.CloseFont` to dispose of it.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(System.String file.Name) | $directionstring | path to font file. |
| $(Single ptsize.Name) | $directionfloat | point size to use for the newly-opened font. |

**Returns**

a valid TTF_Font, or `null` on failure; call `SDL.GetError` for more information.

**Thread safety**

It is safe to call this function from any thread.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.OpenFont(System.String,System.Single)`

### `TTF.OpenFontIO`

```csharp
public static IntPtr OpenFontIO(IntPtr src, bool closeio, float ptsize);
```

**SDL declaration**

extern SDL_DECLSPEC TTF_Font * SDLCALL TTF_OpenFontIO(SDL_IOStream *src, bool closeio, float ptsize);

Create a font from an SDL_IOStream, using a specified point size.

Some .fon fonts will have several sizes embedded in the file, so the point size becomes the index of choosing which size. If the value is too high, the last indexed size will be the default.

If `closeio` is `true`, `src` will be automatically closed once the font is closed. Otherwise you should keep `src` open until the font is closed.

When done with the returned TTF_Font, use `TTF.CloseFont` to dispose of it.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr src.Name) | $directionIntPtr | an SDL_IOStream to provide a font file's data. |
| $(Boolean closeio.Name) | $directionbool | `true` to close `src` when the font is closed, `false` to leave it open. |
| $(Single ptsize.Name) | $directionfloat | point size to use for the newly-opened font. |

**Returns**

a valid TTF_Font, or `null` on failure; call `SDL.GetError` for more information.

**Thread safety**

It is safe to call this function from any thread.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.OpenFontIO(System.IntPtr,System.Boolean,System.Single)`

### `TTF.OpenFontWithProperties`

```csharp
public static IntPtr OpenFontWithProperties(uint props);
```

**SDL declaration**

extern SDL_DECLSPEC TTF_Font * SDLCALL TTF_OpenFontWithProperties(SDL_PropertiesID props);

Create a font with the specified properties.

These are the supported properties:

- `TTF.Props.FontCreateFilenameString`: the font file to open, if an SDL_IOStream isn't being used. This is required if `TTF.Props.FontCreateIOStreamPointer` and `TTF.Props.FontCreateExistingFont` aren't set.
- `TTF.Props.FontCreateIOStreamPointer`: an SDL_IOStream containing the font to be opened. This should not be closed until the font is closed. This is required if `TTF.Props.FontCreateFilenameString` and `TTF.Props.FontCreateExistingFont` aren't set.
- `TTF.Props.FontCreateIOStreamOffsetNumber`: the offset in the iostream for the beginning of the font, defaults to 0.
- `TTF.Props.FontCreateIOStreamAutoCloseBoolean`: `true` if closing the font should also close the associated SDL_IOStream.
- `TTF.Props.FontCreateSizeFloat`: the point size of the font. Some .fon fonts will have several sizes embedded in the file, so the point size becomes the index of choosing which size. If the value is too high, the last indexed size will be the default.
- `TTF.Props.FontCreateFaceNumber`: the face index of the font, if the font contains multiple font faces.
- `TTF.Props.FontCreateHorizontalDPINumber`: the horizontal DPI to use for font rendering, defaults to `TTF.Props.FontCreateVerticalDPINumber` if set, or 72 otherwise.
- `TTF.Props.FontCreateVerticalDPINumber`: the vertical DPI to use for font rendering, defaults to `TTF.Props.FontCreateHorizontalDPINumber` if set, or 72 otherwise.
- `TTF.Props.FontCreateExistingFont`: an optional TTF_Font that, if set, if set, will be used as the font data source and the initial size and style of the new font.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(UInt32 props.Name) | $directionuint | the properties to use. |

**Returns**

a valid TTF_Font, or `null` on failure; call `SDL.GetError` for more information.

**Thread safety**

It is safe to call this function from any thread.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.OpenFontWithProperties(System.UInt32)`

### `TTF.Quit`

```csharp
public static void Quit();
```

**SDL declaration**

extern SDL_DECLSPEC void SDLCALL TTF_Quit(void);

Deinitialize SDL_ttf.

You must call this when done with the library, to free internal resources. It is safe to call this when the library isn't initialized, as it will just return immediately.

Once you have as many quit calls as you have had successful calls to `TTF.Init`, the library will actually deinitialize.

Please note that this does not automatically close any fonts that are still open at the time of deinitialization, and it is possibly not safe to close them afterwards, as parts of the library will no longer be initialized deal with it. A well-written program should call `TTF.CloseFont` on any open fonts before calling this function!

**Thread safety**

It is safe to call this function from any thread.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.Quit`

### `TTF.RemoveFallbackFont`

```csharp
public static void RemoveFallbackFont(IntPtr font, IntPtr fallback);
```

**SDL declaration**

extern SDL_DECLSPEC void SDLCALL TTF_RemoveFallbackFont(TTF_Font *font, TTF_Font *fallback);

Remove a fallback font.

This updates any TTF_Text objects using this font.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr font.Name) | $directionIntPtr | the font to modify. |
| $(IntPtr fallback.Name) | $directionIntPtr | the font to remove as a fallback. |

**Thread safety**

This function should be called on the thread that created both fonts.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.RemoveFallbackFont(System.IntPtr,System.IntPtr)`

### `TTF.RenderGlyphBlended`

```csharp
public static IntPtr RenderGlyphBlended(IntPtr font, ulong ch, SDL.Color fg);
```

**SDL declaration**

extern SDL_DECLSPEC SDL_Surface * SDLCALL TTF_RenderGlyph_Blended(TTF_Font *font, Uint32 ch, SDL_Color fg);

Render a single UNICODE codepoint at high quality to a new ARGB surface.

This function will allocate a new 32-bit, ARGB surface, using alpha blending to dither the font with the given color. This function returns the new surface, or `null` if there was an error.

The glyph is rendered without any padding or centering in the X direction, and aligned normally in the Y direction.

You can render at other quality levels with `TTF.RenderGlyphSolid`, `TTF.RenderGlyphShaded`, and `TTF.RenderGlyphLCD`.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr font.Name) | $directionIntPtr | the font to render with. |
| $(UInt64 ch.Name) | $directionulong | the codepoint to render. |
| $(Color fg.Name) | $directionSDL.Color | the foreground color for the text. |

**Returns**

a new 32-bit, ARGB surface, or `null` if there was an error.

**Thread safety**

This function should be called on the thread that created the font.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.RenderGlyphBlended(System.IntPtr,System.UInt64,SDL3.SDL.Color)`

### `TTF.RenderGlyphLCD`

```csharp
public static IntPtr RenderGlyphLCD(IntPtr font, uint ch, SDL.Color fg, SDL.Color bg);
```

**SDL declaration**

extern SDL_DECLSPEC SDL_Surface * SDLCALL TTF_RenderGlyph_LCD(TTF_Font *font, Uint32 ch, SDL_Color fg, SDL_Color bg);

Render a single UNICODE codepoint at LCD subpixel quality to a new ARGB surface.

This function will allocate a new 32-bit, ARGB surface, and render alpha-blended text using FreeType's LCD subpixel rendering. This function returns the new surface, or `null` if there was an error.

The glyph is rendered without any padding or centering in the X direction, and aligned normally in the Y direction.

You can render at other quality levels with `TTF.RenderGlyphSolid`, `TTF.RenderGlyphShaded`, and `TTF.RenderGlyphBlended`.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr font.Name) | $directionIntPtr | the font to render with. |
| $(UInt32 ch.Name) | $directionuint | the codepoint to render. |
| $(Color fg.Name) | $directionSDL.Color | the foreground color for the text. |
| $(Color bg.Name) | $directionSDL.Color | the background color for the text. |

**Returns**

a new 32-bit, ARGB surface, or `null` if there was an error.

**Thread safety**

This function should be called on the thread that created the font.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.RenderGlyphLCD(System.IntPtr,System.UInt32,SDL3.SDL.Color,SDL3.SDL.Color)`

### `TTF.RenderGlyphShaded`

```csharp
public static IntPtr RenderGlyphShaded(IntPtr font, uint ch, SDL.Color fg, SDL.Color bg);
```

**SDL declaration**

extern SDL_DECLSPEC SDL_Surface * SDLCALL TTF_RenderGlyph_Shaded(TTF_Font *font, Uint32 ch, SDL_Color fg, SDL_Color bg);

Render a single UNICODE codepoint at high quality to a new 8-bit surface.

This function will allocate a new 8-bit, palettized surface. The surface's 0 pixel will be the specified background color, while other pixels have varying degrees of the foreground color. This function returns the new surface, or `null` if there was an error.

The glyph is rendered without any padding or centering in the X direction, and aligned normally in the Y direction.

You can render at other quality levels with `TTF.RenderGlyphSolid`, `TTF.RenderGlyphBlended`, and `TTF.RenderGlyphLCD`.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr font.Name) | $directionIntPtr | the font to render with. |
| $(UInt32 ch.Name) | $directionuint | the codepoint to render. |
| $(Color fg.Name) | $directionSDL.Color | the foreground color for the text. |
| $(Color bg.Name) | $directionSDL.Color | the background color for the text. |

**Returns**

a new 8-bit, palettized surface, or `null` if there was an error.

**Thread safety**

This function should be called on the thread that created the font.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.RenderGlyphShaded(System.IntPtr,System.UInt32,SDL3.SDL.Color,SDL3.SDL.Color)`

### `TTF.RenderGlyphSolid`

```csharp
public static IntPtr RenderGlyphSolid(IntPtr font, uint ch, SDL.Color fg);
```

**SDL declaration**

extern SDL_DECLSPEC SDL_Surface * SDLCALL TTF_RenderGlyph_Solid(TTF_Font *font, Uint32 ch, SDL_Color fg);

Render a single 32-bit glyph at fast quality to a new 8-bit surface.

This function will allocate a new 8-bit, palettized surface. The surface's 0 pixel will be the colorkey, giving a transparent background. The 1 pixel will be set to the text color.

The glyph is rendered without any padding or centering in the X direction, and aligned normally in the Y direction.

You can render at other quality levels with `TTF.RenderGlyphShaded`, `TTF.RenderGlyphBlended`, and `TTF.RenderGlyphLCD`.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr font.Name) | $directionIntPtr | the font to render with. |
| $(UInt32 ch.Name) | $directionuint | the character to render. |
| $(Color fg.Name) | $directionSDL.Color | the foreground color for the text. |

**Returns**

a new 8-bit, palettized surface, or `null` if there was an error.

**Thread safety**

This function should be called on the thread that created the font.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.RenderGlyphSolid(System.IntPtr,System.UInt32,SDL3.SDL.Color)`

### `TTF.RenderTextBlended`

```csharp
public static IntPtr RenderTextBlended(IntPtr font, byte* text, UIntPtr length, SDL.Color fg);
```

**SDL declaration**

extern SDL_DECLSPEC SDL_Surface * SDLCALL TTF_RenderText_Blended(TTF_Font *font, const char *text, size_t length, SDL_Color fg);

Render UTF-8 text at high quality to a new ARGB surface.

This function will allocate a new 32-bit, ARGB surface, using alpha blending to dither the font with the given color. This function returns the new surface, or `null` if there was an error.

This will not word-wrap the string; you'll get a surface with a single line of text, as long as the string requires. You can use `TTF.RenderTextBlendedWrapped` instead if you need to wrap the output to multiple lines.

This will not wrap on newline characters.

You can render at other quality levels with `TTF.RenderTextSolid`, `TTF.RenderTextShaded`, and `TTF.RenderTextLCD`.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr font.Name) | $directionIntPtr | the font to render with. |
| $(Byte* text.Name) | $directionbyte* | text to render, in UTF-8 encoding. |
| $(UIntPtr length.Name) | $directionUIntPtr | the length of the text, in bytes, or 0 for `null` terminated text. |
| $(Color fg.Name) | $directionSDL.Color | the foreground color for the text. |

**Returns**

a new 32-bit, ARGB surface, or `null` if there was an error.

**Thread safety**

This function should be called on the thread that created the font.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.RenderTextBlended(System.IntPtr,System.Byte*,System.UIntPtr,SDL3.SDL.Color)`

### `TTF.RenderTextBlended`

```csharp
public static IntPtr RenderTextBlended(IntPtr font, IntPtr text, UIntPtr length, SDL.Color fg);
```

**SDL declaration**

extern SDL_DECLSPEC SDL_Surface * SDLCALL TTF_RenderText_Blended(TTF_Font *font, const char *text, size_t length, SDL_Color fg);

Render UTF-8 text at high quality to a new ARGB surface.

This function will allocate a new 32-bit, ARGB surface, using alpha blending to dither the font with the given color. This function returns the new surface, or `null` if there was an error.

This will not word-wrap the string; you'll get a surface with a single line of text, as long as the string requires. You can use `TTF.RenderTextBlendedWrapped` instead if you need to wrap the output to multiple lines.

This will not wrap on newline characters.

You can render at other quality levels with `TTF.RenderTextSolid`, `TTF.RenderTextShaded`, and `TTF.RenderTextLCD`.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr font.Name) | $directionIntPtr | the font to render with. |
| $(IntPtr text.Name) | $directionIntPtr | text to render, in UTF-8 encoding. |
| $(UIntPtr length.Name) | $directionUIntPtr | the length of the text, in bytes, or 0 for `null` terminated text. |
| $(Color fg.Name) | $directionSDL.Color | the foreground color for the text. |

**Returns**

a new 32-bit, ARGB surface, or `null` if there was an error.

**Thread safety**

This function should be called on the thread that created the font.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.RenderTextBlended(System.IntPtr,System.IntPtr,System.UIntPtr,SDL3.SDL.Color)`

### `TTF.RenderTextBlended`

```csharp
public static IntPtr RenderTextBlended(IntPtr font, string text, UIntPtr length, SDL.Color fg);
```

**SDL declaration**

extern SDL_DECLSPEC SDL_Surface * SDLCALL TTF_RenderText_Blended(TTF_Font *font, const char *text, size_t length, SDL_Color fg);

Render UTF-8 text at high quality to a new ARGB surface.

This function will allocate a new 32-bit, ARGB surface, using alpha blending to dither the font with the given color. This function returns the new surface, or `null` if there was an error.

This will not word-wrap the string; you'll get a surface with a single line of text, as long as the string requires. You can use `TTF.RenderTextBlendedWrapped` instead if you need to wrap the output to multiple lines.

This will not wrap on newline characters.

You can render at other quality levels with `TTF.RenderTextSolid`, `TTF.RenderTextShaded`, and `TTF.RenderTextLCD`.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr font.Name) | $directionIntPtr | the font to render with. |
| $(System.String text.Name) | $directionstring | text to render, in UTF-8 encoding. |
| $(UIntPtr length.Name) | $directionUIntPtr | the length of the text, in bytes, or 0 for `null` terminated text. |
| $(Color fg.Name) | $directionSDL.Color | the foreground color for the text. |

**Returns**

a new 32-bit, ARGB surface, or `null` if there was an error.

**Thread safety**

This function should be called on the thread that created the font.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.RenderTextBlended(System.IntPtr,System.String,System.UIntPtr,SDL3.SDL.Color)`

### `TTF.RenderTextBlendedWrapped`

```csharp
public static IntPtr RenderTextBlendedWrapped(IntPtr font, string text, UIntPtr length, SDL.Color fg, int wrapWidth);
```

**SDL declaration**

extern SDL_DECLSPEC SDL_Surface * SDLCALL TTF_RenderText_Blended_Wrapped(TTF_Font *font, const char *text, size_t length, SDL_Color fg, int wrap_width);

Render word-wrapped UTF-8 text at high quality to a new ARGB surface.

This function will allocate a new 32-bit, ARGB surface, using alpha blending to dither the font with the given color. This function returns the new surface, or `null` if there was an error.

Text is wrapped to multiple lines on line endings and on word boundaries if it extends beyond `wrapWidth` in pixels.

If wrap_width is 0, this function will only wrap on newline characters.

You can render at other quality levels with `TTF.RenderTextSolidWrapped`, `TTF.RenderTextShadedWrapped`, and `TTF.RenderTextLCDWrapped`.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr font.Name) | $directionIntPtr | the font to render with. |
| $(System.String text.Name) | $directionstring | text to render, in UTF-8 encoding. |
| $(UIntPtr length.Name) | $directionUIntPtr | the length of the text, in bytes, or 0 for `null` terminated text. |
| $(Color fg.Name) | $directionSDL.Color | the foreground color for the text. |
| $(Int32 wrapWidth.Name) | $directionint | the maximum width of the text surface or 0 to wrap on newline characters. |

**Returns**

a new 32-bit, ARGB surface, or `null` if there was an error.

**Thread safety**

This function should be called on the thread that created the font.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.RenderTextBlendedWrapped(System.IntPtr,System.String,System.UIntPtr,SDL3.SDL.Color,System.Int32)`

### `TTF.RenderTextLCD`

```csharp
public static IntPtr RenderTextLCD(IntPtr font, string text, UIntPtr length, SDL.Color fg, SDL.Color bg);
```

**SDL declaration**

extern SDL_DECLSPEC SDL_Surface * SDLCALL TTF_RenderText_LCD(TTF_Font *font, const char *text, size_t length, SDL_Color fg, SDL_Color bg);

Render UTF-8 text at LCD subpixel quality to a new ARGB surface.

This function will allocate a new 32-bit, ARGB surface, and render alpha-blended text using FreeType's LCD subpixel rendering. This function returns the new surface, or `null` if there was an error.

This will not word-wrap the string; you'll get a surface with a single line of text, as long as the string requires. You can use `TTF.RenderTextLCDWrapped` instead if you need to wrap the output to multiple lines.

This will not wrap on newline characters.

You can render at other quality levels with `TTF.RenderTextSolid`, `TTF.RenderTextShaded`, and `TTF.RenderTextBlended`.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr font.Name) | $directionIntPtr | the font to render with. |
| $(System.String text.Name) | $directionstring | text to render, in UTF-8 encoding. |
| $(UIntPtr length.Name) | $directionUIntPtr | the length of the text, in bytes, or 0 for `null` terminated text. |
| $(Color fg.Name) | $directionSDL.Color | the foreground color for the text. |
| $(Color bg.Name) | $directionSDL.Color | the background color for the text. |

**Returns**

a new 32-bit, ARGB surface, or `null` if there was an error.

**Thread safety**

This function should be called on the thread that created the font.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.RenderTextLCD(System.IntPtr,System.String,System.UIntPtr,SDL3.SDL.Color,SDL3.SDL.Color)`

### `TTF.RenderTextLCDWrapped`

```csharp
public static IntPtr RenderTextLCDWrapped(IntPtr font, string text, UIntPtr length, SDL.Color fg, SDL.Color bg, int wrapWidth);
```

**SDL declaration**

extern SDL_DECLSPEC SDL_Surface * SDLCALL TTF_RenderText_LCD_Wrapped(TTF_Font *font, const char *text, size_t length, SDL_Color fg, SDL_Color bg, int wrap_width);

Render word-wrapped UTF-8 text at LCD subpixel quality to a new ARGB surface.

This function will allocate a new 32-bit, ARGB surface, and render alpha-blended text using FreeType's LCD subpixel rendering. This function returns the new surface, or `null` if there was an error.

Text is wrapped to multiple lines on line endings and on word boundaries if it extends beyond `wrapWidth` in pixels.

If `wrapWidth` is 0, this function will only wrap on newline characters.

You can render at other quality levels with `TTF.RenderTextSolidWrapped`, `TTF.RenderTextShadedWrapped`, and `TTF.RenderTextBlendedWrapped`.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr font.Name) | $directionIntPtr | the font to render with. |
| $(System.String text.Name) | $directionstring | text to render, in UTF-8 encoding. |
| $(UIntPtr length.Name) | $directionUIntPtr | the length of the text, in bytes, or 0 for `null` terminated text. |
| $(Color fg.Name) | $directionSDL.Color | the foreground color for the text. |
| $(Color bg.Name) | $directionSDL.Color | the background color for the text. |
| $(Int32 wrapWidth.Name) | $directionint | the maximum width of the text surface or 0 to wrap on newline characters. |

**Returns**

a new 32-bit, ARGB surface, or `null` if there was an error.

**Thread safety**

This function should be called on the thread that created the font.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.RenderTextLCDWrapped(System.IntPtr,System.String,System.UIntPtr,SDL3.SDL.Color,SDL3.SDL.Color,System.Int32)`

### `TTF.RenderTextShaded`

```csharp
public static IntPtr RenderTextShaded(IntPtr font, string text, UIntPtr length, SDL.Color fg, SDL.Color bg);
```

**SDL declaration**

extern SDL_DECLSPEC SDL_Surface * SDLCALL TTF_RenderText_Shaded(TTF_Font *font, const char *text, size_t length, SDL_Color fg, SDL_Color bg);

Render UTF-8 text at high quality to a new 8-bit surface.

This function will allocate a new 8-bit, palettized surface. The surface's 0 pixel will be the specified background color, while other pixels have varying degrees of the foreground color. This function returns the new surface, or `null` if there was an error.

This will not word-wrap the string; you'll get a surface with a single line of text, as long as the string requires. You can use `TTF.RenderTextShadedWrapped` instead if you need to wrap the output to multiple lines.

This will not wrap on newline characters.

You can render at other quality levels with `TTF.RenderTextSolid`, `TTF.RenderTextBlended`, and `TTF.RenderTextLCD`.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr font.Name) | $directionIntPtr | the font to render with. |
| $(System.String text.Name) | $directionstring | text to render, in UTF-8 encoding. |
| $(UIntPtr length.Name) | $directionUIntPtr | the length of the text, in bytes, or 0 for `null` terminated text. |
| $(Color fg.Name) | $directionSDL.Color | the foreground color for the text. |
| $(Color bg.Name) | $directionSDL.Color | the background color for the text. |

**Returns**

a new 8-bit, palettized surface, or `null` if there was an error.

**Thread safety**

This function should be called on the thread that created the font.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.RenderTextShaded(System.IntPtr,System.String,System.UIntPtr,SDL3.SDL.Color,SDL3.SDL.Color)`

### `TTF.RenderTextShadedWrapped`

```csharp
public static IntPtr RenderTextShadedWrapped(IntPtr font, string text, UIntPtr length, SDL.Color fg, SDL.Color bg, int wrapWidth);
```

**SDL declaration**

extern SDL_DECLSPEC SDL_Surface * SDLCALL TTF_RenderText_Shaded_Wrapped(TTF_Font *font, const char *text, size_t length, SDL_Color fg, SDL_Color bg, int wrap_width);

Render word-wrapped UTF-8 text at high quality to a new 8-bit surface.

This function will allocate a new 8-bit, palettized surface. The surface's 0 pixel will be the specified background color, while other pixels have varying degrees of the foreground color. This function returns the new surface, or `null` if there was an error.

Text is wrapped to multiple lines on line endings and on word boundaries if it extends beyond `wrapWidth` in pixels.

If wrap_width is 0, this function will only wrap on newline characters.

You can render at other quality levels with `TTF.RenderTextSolidWrapped`, `TTF.RenderTextBlendedWrapped`, and `TTF.RenderTextLCDWrapped`.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr font.Name) | $directionIntPtr | the font to render with. |
| $(System.String text.Name) | $directionstring | text to render, in UTF-8 encoding. |
| $(UIntPtr length.Name) | $directionUIntPtr | the length of the text, in bytes, or 0 for `null` terminated text. |
| $(Color fg.Name) | $directionSDL.Color | the foreground color for the text. |
| $(Color bg.Name) | $directionSDL.Color | the background color for the text. |
| $(Int32 wrapWidth.Name) | $directionint | the maximum width of the text surface or 0 to wrap on newline characters. |

**Returns**

a new 8-bit, palettized surface, or `null` if there was an error.

**Thread safety**

This function should be called on the thread that created the font.

**XML member id:** `M:SDL3.TTF.RenderTextShadedWrapped(System.IntPtr,System.String,System.UIntPtr,SDL3.SDL.Color,SDL3.SDL.Color,System.Int32)`

### `TTF.RenderTextSolid`

```csharp
public static IntPtr RenderTextSolid(IntPtr font, byte* text, UIntPtr length, SDL.Color fg);
```

**SDL declaration**

extern SDL_DECLSPEC SDL_Surface * SDLCALL TTF_RenderText_Solid(TTF_Font *font, const char *text, size_t length, SDL_Color fg);

Render UTF-8 text at fast quality to a new 8-bit surface.

This function will allocate a new 8-bit, palettized surface. The surface's 0 pixel will be the colorkey, giving a transparent background. The 1 pixel will be set to the text color.

This will not word-wrap the string; you'll get a surface with a single line of text, as long as the string requires. You can use `TTF.RenderTextSolidWrapped` instead if you need to wrap the output to multiple lines.

This will not wrap on newline characters.

You can render at other quality levels with `TTF.RenderTextShaded`, TTF_RenderText_Blended, and `TTF.RenderTextLCD`.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr font.Name) | $directionIntPtr | the font to render with. |
| $(Byte* text.Name) | $directionbyte* | text to render, in UTF-8 encoding. |
| $(UIntPtr length.Name) | $directionUIntPtr | the length of the text, in bytes, or 0 for `null` terminated text. |
| $(Color fg.Name) | $directionSDL.Color | the foreground color for the text. |

**Returns**

a new 8-bit, palettized surface, or `null` if there was an error.

**Thread safety**

This function should be called on the thread that created the font.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.RenderTextSolid(System.IntPtr,System.Byte*,System.UIntPtr,SDL3.SDL.Color)`

### `TTF.RenderTextSolid`

```csharp
public static IntPtr RenderTextSolid(IntPtr font, IntPtr text, UIntPtr length, SDL.Color fg);
```

**SDL declaration**

extern SDL_DECLSPEC SDL_Surface * SDLCALL TTF_RenderText_Solid(TTF_Font *font, const char *text, size_t length, SDL_Color fg);

Render UTF-8 text at fast quality to a new 8-bit surface.

This function will allocate a new 8-bit, palettized surface. The surface's 0 pixel will be the colorkey, giving a transparent background. The 1 pixel will be set to the text color.

This will not word-wrap the string; you'll get a surface with a single line of text, as long as the string requires. You can use `TTF.RenderTextSolidWrapped` instead if you need to wrap the output to multiple lines.

This will not wrap on newline characters.

You can render at other quality levels with `TTF.RenderTextShaded`, TTF_RenderText_Blended, and `TTF.RenderTextLCD`.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr font.Name) | $directionIntPtr | the font to render with. |
| $(IntPtr text.Name) | $directionIntPtr | text to render, in UTF-8 encoding. |
| $(UIntPtr length.Name) | $directionUIntPtr | the length of the text, in bytes, or 0 for `null` terminated text. |
| $(Color fg.Name) | $directionSDL.Color | the foreground color for the text. |

**Returns**

a new 8-bit, palettized surface, or `null` if there was an error.

**Thread safety**

This function should be called on the thread that created the font.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.RenderTextSolid(System.IntPtr,System.IntPtr,System.UIntPtr,SDL3.SDL.Color)`

### `TTF.RenderTextSolid`

```csharp
public static IntPtr RenderTextSolid(IntPtr font, string text, UIntPtr length, SDL.Color fg);
```

**SDL declaration**

extern SDL_DECLSPEC SDL_Surface * SDLCALL TTF_RenderText_Solid(TTF_Font *font, const char *text, size_t length, SDL_Color fg);

Render UTF-8 text at fast quality to a new 8-bit surface.

This function will allocate a new 8-bit, palettized surface. The surface's 0 pixel will be the colorkey, giving a transparent background. The 1 pixel will be set to the text color.

This will not word-wrap the string; you'll get a surface with a single line of text, as long as the string requires. You can use `TTF.RenderTextSolidWrapped` instead if you need to wrap the output to multiple lines.

This will not wrap on newline characters.

You can render at other quality levels with `TTF.RenderTextShaded`, TTF_RenderText_Blended, and `TTF.RenderTextLCD`.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr font.Name) | $directionIntPtr | the font to render with. |
| $(System.String text.Name) | $directionstring | text to render, in UTF-8 encoding. |
| $(UIntPtr length.Name) | $directionUIntPtr | the length of the text, in bytes, or 0 for `null` terminated text. |
| $(Color fg.Name) | $directionSDL.Color | the foreground color for the text. |

**Returns**

a new 8-bit, palettized surface, or `null` if there was an error.

**Thread safety**

This function should be called on the thread that created the font.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.RenderTextSolid(System.IntPtr,System.String,System.UIntPtr,SDL3.SDL.Color)`

### `TTF.RenderTextSolidWrapped`

```csharp
public static IntPtr RenderTextSolidWrapped(IntPtr font, string text, UIntPtr length, SDL.Color fg, int wrapLength);
```

**SDL declaration**

extern SDL_DECLSPEC SDL_Surface * SDLCALL TTF_RenderText_Solid_Wrapped(TTF_Font *font, const char *text, size_t length, SDL_Color fg, int wrapLength);

Render word-wrapped UTF-8 text at fast quality to a new 8-bit surface.

This function will allocate a new 8-bit, palettized surface. The surface's 0 pixel will be the colorkey, giving a transparent background. The 1 pixel will be set to the text color.

Text is wrapped to multiple lines on line endings and on word boundaries if it extends beyond `wrapLength` in pixels.

If wrapLength is 0, this function will only wrap on newline characters.

You can render at other quality levels with `TTF.RenderTextShadedWrapped`, `TTF.RenderTextBlendedWrapped`, and TTF_RenderText_LCD_Wrapped.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr font.Name) | $directionIntPtr | the font to render with. |
| $(System.String text.Name) | $directionstring | text to render, in UTF-8 encoding. |
| $(UIntPtr length.Name) | $directionUIntPtr | the length of the text, in bytes, or 0 for `null` terminated text. |
| $(Color fg.Name) | $directionSDL.Color | the foreground color for the text. |
| $(Int32 wrapLength.Name) | $directionint | the maximum width of the text surface or 0 to wrap on newline characters. |

**Returns**

a new 8-bit, palettized surface, or `null` if there was an error.

**Thread safety**

This function should be called on the thread that created the font.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.RenderTextSolidWrapped(System.IntPtr,System.String,System.UIntPtr,SDL3.SDL.Color,System.Int32)`

### `TTF.SetFontDirection`

```csharp
public static bool SetFontDirection(IntPtr font, TTF.Direction direction);
```

**SDL declaration**

extern SDL_DECLSPEC bool SDLCALL TTF_SetFontDirection(TTF_Font *font, TTF_Direction direction);

Set the direction to be used for text shaping by a font.

This function only supports left-to-right text shaping if SDL_ttf was not built with HarfBuzz support.

This updates any TTF_Text objects using this font.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr font.Name) | $directionIntPtr | the font to modify. |
| $(Direction direction.Name) | $directionTTF.Direction | the new direction for text to flow. |

**Returns**

`true` on success or `false` on failure; call `SDL.GetError` for more information.

**Thread safety**

This function should be called on the thread that created the font.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.SetFontDirection(System.IntPtr,SDL3.TTF.Direction)`

### `TTF.SetFontHinting`

```csharp
public static void SetFontHinting(IntPtr font, TTF.HintingFlags hinting);
```

**SDL declaration**

extern SDL_DECLSPEC void SDLCALL TTF_SetFontHinting(TTF_Font *font, TTF_HintingFlags hinting);

Set a font's current hinter setting.

This updates any `TTF.TTFText` objects using this font, and clears already-generated glyphs, if any, from the cache.

The hinter setting is a single value:

- `TTF.HintingFlags.Normal`
- `TTF.HintingFlags.Light`
- `TTF.HintingFlags.Mono`
- `TTF.HintingFlags.None`
- `TTF.HintingFlags.LightSubpixel` (available in SDL_ttf 3.0.0 and later)

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr font.Name) | $directionIntPtr | the font to set a new hinter setting on. |
| $(HintingFlags hinting.Name) | $directionTTF.HintingFlags | the new hinter setting. |

**Thread safety**

This function should be called on the thread that created the font.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.SetFontHinting(System.IntPtr,SDL3.TTF.HintingFlags)`

### `TTF.SetFontKerning`

```csharp
public static void SetFontKerning(IntPtr font, bool enabled);
```

**SDL declaration**

extern SDL_DECLSPEC void SDLCALL TTF_SetFontKerning(TTF_Font *font, bool enabled);

Set if kerning is enabled for a font.

Newly-opened fonts default to allowing kerning. This is generally a good policy unless you have a strong reason to disable it, as it tends to produce better rendering (with kerning disabled, some fonts might render the word `kerning` as something that looks like `keming` for example).

This updates any `TTF.TTFText` objects using this font.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr font.Name) | $directionIntPtr | the font to set kerning on. |
| $(Boolean enabled.Name) | $directionbool | `true` to enable kerning, `false` to disable. |

**Thread safety**

This function should be called on the thread that created the font.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.SetFontKerning(System.IntPtr,System.Boolean)`

### `TTF.SetFontLanguage`

```csharp
public static bool SetFontLanguage(IntPtr font, string languageBcp47);
```

**SDL declaration**

extern SDL_DECLSPEC bool TTF_SetFontLanguage(TTF_Font *font, const char *language_bcp47);

Set language to be used for text shaping by a font.

If SDL_ttf was not built with HarfBuzz support, this function returns `false`.

This updates any `TTF.TTFText` objects using this font.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr font.Name) | $directionIntPtr | the font to specify a language for. |
| $(System.String languageBcp47.Name) | $directionstring | a `null`-terminated string containing the desired language's BCP47 code. Or `null` to reset the value. |

**Returns**

`true` on success or `false` on failure; call `SDL.GetError` for more information.

**Thread safety**

This function should be called on the thread that created the font.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.SetFontLanguage(System.IntPtr,System.String)`

### `TTF.SetFontLineSkip`

```csharp
public static void SetFontLineSkip(IntPtr font, int lineskip);
```

**SDL declaration**

extern SDL_DECLSPEC void SDLCALL TTF_SetFontLineSkip(TTF_Font *font, int lineskip);

Set the spacing between lines of text for a font.

This updates any `TTF.TTFText` objects using this font.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr font.Name) | $directionIntPtr | the font to modify. |
| $(Int32 lineskip.Name) | $directionint | the new line spacing for the font. |

**Thread safety**

This function should be called on the thread that created the font.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.SetFontLineSkip(System.IntPtr,System.Int32)`

### `TTF.SetFontOutline`

```csharp
public static bool SetFontOutline(IntPtr font, int outline);
```

**SDL declaration**

extern SDL_DECLSPEC bool SDLCALL TTF_SetFontOutline(TTF_Font *font, int outline);

Set a font's current outline.

This uses the font properties `TTF.Props.FontOutlineLineCapNumber`, `TTF.Props.FontOutlineLineJoinNumber`, and `TTF.Props.FontOutlineMiterLimitNumber` when setting the font outline.

This updates any `TTF.TTFText` objects using this font, and clears already-generated glyphs, if any, from the cache.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr font.Name) | $directionIntPtr | the font to set a new outline on. |
| $(Int32 outline.Name) | $directionint | positive outline value, 0 to default. |

**Returns**

`true` on success or `false` on failure; call `SDL.GetError` for more information.

**Thread safety**

This function should be called on the thread that created the font.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.SetFontOutline(System.IntPtr,System.Int32)`

### `TTF.SetFontScript`

```csharp
public static bool SetFontScript(IntPtr font, uint script);
```

**SDL declaration**

extern SDL_DECLSPEC bool SDLCALL TTF_SetFontScript(TTF_Font *font, Uint32 script);

Set the script to be used for text shaping by a font.

This returns `false` if SDL_ttf isn't built with HarfBuzz support.

This updates any `TTF.TTFText` objects using this font.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr font.Name) | $directionIntPtr | the font to modify. |
| $(UInt32 script.Name) | $directionuint | an [ISO 15924 code](https://unicode.org/iso15924/iso15924-codes.html) . |

**Returns**

`true` on success or `false` on failure; call `SDL.GetError` for more information.

**Thread safety**

This function is not thread-safe.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.SetFontScript(System.IntPtr,System.UInt32)`

### `TTF.SetFontSDF`

```csharp
public static bool SetFontSDF(IntPtr font, bool enabled);
```

**SDL declaration**

extern SDL_DECLSPEC bool TTF_SetFontSDF(TTF_Font *font, bool enabled);

Enable Signed Distance Field rendering for a font.

SDF is a technique that helps fonts look sharp even when scaling and rotating, and requires special shader support for display.

This works with Blended APIs, and generates the raw signed distance values in the alpha channel of the resulting texture.

This updates any `TTF.TTFText` objects using this font, and clears already-generated glyphs, if any, from the cache.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr font.Name) | $directionIntPtr | the font to set SDF support on. |
| $(Boolean enabled.Name) | $directionbool | `true` to enable SDF, `false` to disable. |

**Returns**

`true` on success or `false` on failure; call `SDL.GetError` for more information.

**Thread safety**

This function should be called on the thread that created the font.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.SetFontSDF(System.IntPtr,System.Boolean)`

### `TTF.SetFontSize`

```csharp
public static bool SetFontSize(IntPtr font, float ptsize);
```

**SDL declaration**

extern SDL_DECLSPEC bool SDLCALL TTF_SetFontSize(TTF_Font *font, float ptsize);

Set a font's size dynamically.

This updates any `TTF.TTFText` objects using this font, and clears already-generated glyphs, if any, from the cache.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr font.Name) | $directionIntPtr | the font to resize. |
| $(Single ptsize.Name) | $directionfloat | the new point size. |

**Returns**

`true` on success or `false` on failure; call `SDL.GetError` for more information.

**Thread safety**

This function should be called on the thread that created the font.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.SetFontSize(System.IntPtr,System.Single)`

### `TTF.SetFontSizeDPI`

```csharp
public static bool SetFontSizeDPI(IntPtr font, float ptsize, int hdpi, int vdpi);
```

**SDL declaration**

extern SDL_DECLSPEC bool SDLCALL TTF_SetFontSizeDPI(TTF_Font *font, float ptsize, int hdpi, int vdpi);

Set font size dynamically with target resolutions, in dots per inch.

This updates any `TTF.TTFText` objects using this font, and clears already-generated glyphs, if any, from the cache.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr font.Name) | $directionIntPtr | the font to resize. |
| $(Single ptsize.Name) | $directionfloat | the new point size. |
| $(Int32 hdpi.Name) | $directionint | the target horizontal DPI. |
| $(Int32 vdpi.Name) | $directionint | the target vertical DPI. |

**Returns**

`true` on success or `false` on failure; call `SDL.GetError` for more information.

**Thread safety**

This function should be called on the thread that created the font.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.SetFontSizeDPI(System.IntPtr,System.Single,System.Int32,System.Int32)`

### `TTF.SetFontStyle`

```csharp
public static void SetFontStyle(IntPtr font, TTF.FontStyleFlags style);
```

**SDL declaration**

extern SDL_DECLSPEC void SDLCALL TTF_SetFontStyle(TTF_Font *font, TTF_FontStyleFlags style);

Set a font's current style.

This updates any TTF_Text objects using this font, and clears already-generated glyphs, if any, from the cache.

The font styles are a set of bit flags, OR'd together:

- `TTF.FontStyleFlags.Normal` (is zero)
- `TTF.FontStyleFlags.Bold`
- `TTF.FontStyleFlags.Italic`
- `TTF.FontStyleFlags.Underline`
- `TTF.FontStyleFlags.Strikethrough`

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr font.Name) | $directionIntPtr | the font to set a new style on. |
| $(FontStyleFlags style.Name) | $directionTTF.FontStyleFlags | the new style values to set, OR'd together. |

**Thread safety**

This function should be called on the thread that created the font.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.SetFontStyle(System.IntPtr,SDL3.TTF.FontStyleFlags)`

### `TTF.SetFontWrapAlignment`

```csharp
public static void SetFontWrapAlignment(IntPtr font, TTF.HorizontalAlignment align);
```

**SDL declaration**

extern SDL_DECLSPEC void SDLCALL TTF_SetFontWrapAlignment(TTF_Font *font, TTF_HorizontalAlignment align);

Set a font's current wrap alignment option.

This updates any `TTF.TTFText` objects using this font.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr font.Name) | $directionIntPtr | the font to set a new wrap alignment option on. |
| $(HorizontalAlignment align.Name) | $directionTTF.HorizontalAlignment | he new wrap alignment option. |

**Thread safety**

This function should be called on the thread that created the font.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.SetFontWrapAlignment(System.IntPtr,SDL3.TTF.HorizontalAlignment)`

### `TTF.SetGPUTextEngineWinding`

```csharp
public static void SetGPUTextEngineWinding(IntPtr engine, TTF.GPUTextEngineWinding winding);
```

**SDL declaration**

extern SDL_DECLSPEC void SDLCALL TTF_SetGPUTextEngineWinding(TTF_TextEngine *engine, TTF_GPUTextEngineWinding winding);

Sets the winding order of the vertices returned by `TTF.GetGPUTextDrawData` for a particular GPU text engine.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr engine.Name) | $directionIntPtr | a TTF_TextEngine object created with `TTF.CreateGPUTextEngine`. |
| $(GPUTextEngineWinding winding.Name) | $directionTTF.GPUTextEngineWinding | the new winding order option. |

**Thread safety**

This function should be called on the thread that created the engine.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.SetGPUTextEngineWinding(System.IntPtr,SDL3.TTF.GPUTextEngineWinding)`

### `TTF.SetTextColor`

```csharp
public static bool SetTextColor(IntPtr text, byte r, byte g, byte b, byte a);
```

**SDL declaration**

extern SDL_DECLSPEC bool SDLCALL TTF_SetTextColor(TTF_Text *text, Uint8 r, Uint8 g, Uint8 b, Uint8 a);

Set the color of a text object.

The default text color is white (255, 255, 255, 255).

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr text.Name) | $directionIntPtr | the `TTF.TTFText` to modify. |
| $(Byte r.Name) | $directionbyte | the red color value in the range of 0-255. |
| $(Byte g.Name) | $directionbyte | the green color value in the range of 0-255. |
| $(Byte b.Name) | $directionbyte | the blue color value in the range of 0-255. |
| $(Byte a.Name) | $directionbyte | the alpha value in the range of 0-255. |

**Returns**

`true` on success or `false` on failure; call `SDL.GetError` for more information.

**Thread safety**

This function should be called on the thread that created the text.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.SetTextColor(System.IntPtr,System.Byte,System.Byte,System.Byte,System.Byte)`

### `TTF.SetTextColorFloat`

```csharp
public static bool SetTextColorFloat(IntPtr text, float r, float g, float b, float a);
```

**SDL declaration**

extern SDL_DECLSPEC bool SDLCALL TTF_SetTextColorFloat(TTF_Text *text, float r, float g, float b, float a);

Set the color of a text object.

The default text color is white (1.0f, 1.0f, 1.0f, 1.0f).

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr text.Name) | $directionIntPtr | the `TTF.TTFText` to modify. |
| $(Single r.Name) | $directionfloat | the red color value, normally in the range of 0-1. |
| $(Single g.Name) | $directionfloat | the green color value, normally in the range of 0-1. |
| $(Single b.Name) | $directionfloat | the blue color value, normally in the range of 0-1. |
| $(Single a.Name) | $directionfloat | the alpha value in the range of 0-1. |

**Returns**

`true` on success or `false` on failure; call `SDL.GetError` for more information.

**Thread safety**

This function should be called on the thread that created the text.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.SetTextColorFloat(System.IntPtr,System.Single,System.Single,System.Single,System.Single)`

### `TTF.SetTextDirection`

```csharp
public static bool SetTextDirection(IntPtr text, TTF.Direction direction);
```

**SDL declaration**

extern SDL_DECLSPEC bool SDLCALL TTF_SetTextDirection(TTF_Text *text, TTF_Direction direction);

Set the direction to be used for text shaping a text object.

This function only supports left-to-right text shaping if SDL_ttf was not built with HarfBuzz support.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr text.Name) | $directionIntPtr | the text to modify. |
| $(Direction direction.Name) | $directionTTF.Direction | the new direction for text to flow. |

**Returns**

`true` on success or `false` on failure; call `SDL.GetError` for more information.

**Thread safety**

This function should be called on the thread that created the text.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.SetTextDirection(System.IntPtr,SDL3.TTF.Direction)`

### `TTF.SetTextEngine`

```csharp
public static bool SetTextEngine(IntPtr text, IntPtr engine);
```

**SDL declaration**

extern SDL_DECLSPEC bool SDLCALL TTF_SetTextEngine(TTF_Text *text, TTF_TextEngine *engine);

Set the text engine used by a text object. This function may cause the internal text representation to be rebuilt.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr text.Name) | $directionIntPtr | the `TTF.TTFText` to modify. |
| $(IntPtr engine.Name) | $directionIntPtr | the text engine to use for drawing. |

**Returns**

`true` on success or `false` on failure; call `SDL.GetError` for more information.

**Thread safety**

This function should be called on the thread that created the text.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.SetTextEngine(System.IntPtr,System.IntPtr)`

### `TTF.SetTextFont`

```csharp
public static bool SetTextFont(IntPtr text, IntPtr font);
```

**SDL declaration**

extern SDL_DECLSPEC bool SDLCALL TTF_SetTextFont(TTF_Text *text, TTF_Font *font);

Set the font used by a text object.

When a text object has a font, any changes to the font will automatically regenerate the text. If you set the font to `null`, the text will continue to render but changes to the font will no longer affect the text.

This function may cause the internal text representation to be rebuilt.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr text.Name) | $directionIntPtr | the `TTF.TTFText` to modify. |
| $(IntPtr font.Name) | $directionIntPtr | the font to use, may be `null`. |

**Returns**

`false` if the pointer is `null`; otherwise, `true`. call `SDL.GetError` for more information

**XML member id:** `M:SDL3.TTF.SetTextFont(System.IntPtr,System.IntPtr)`

### `TTF.SetTextPosition`

```csharp
public static bool SetTextPosition(IntPtr text, int x, int y);
```

**SDL declaration**

extern SDL_DECLSPEC bool SDLCALL TTF_SetTextPosition(TTF_Text *text, int x, int y);

Set the position of a text object.

This can be used to position multiple text objects within a single wrapping text area.

This function may cause the internal text representation to be rebuilt.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr text.Name) | $directionIntPtr | the `TTF.TTFText` to modify. |
| $(Int32 x.Name) | $directionint | the x offset of the upper left corner of this text in pixels. |
| $(Int32 y.Name) | $directionint | the y offset of the upper left corner of this text in pixels. |

**Returns**

`true` on success or `false` on failure; call `SDL.GetError` for more information.

**Thread safety**

This function should be called on the thread that created the text.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.SetTextPosition(System.IntPtr,System.Int32,System.Int32)`

### `TTF.SetTextScript`

```csharp
public static bool SetTextScript(IntPtr text, uint script);
```

**SDL declaration**

extern SDL_DECLSPEC bool SDLCALL TTF_SetTextScript(TTF_Text *text, Uint32 script);

Set the script to be used for text shaping a text object.

TThis returns `false` if SDL_ttf isn't built with HarfBuzz support.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr text.Name) | $directionIntPtr | an [ISO 15924 code](https://unicode.org/iso15924/iso15924-codes.html) . |
| $(UInt32 script.Name) | $directionuint | a script tag in the format used by HarfBuzz. |

**Returns**

`true` on success or `false` on failure; call `SDL.GetError` for more information.

**Thread safety**

This function should be called on the thread that created the text.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.SetTextScript(System.IntPtr,System.UInt32)`

### `TTF.SetTextString`

```csharp
public static bool SetTextString(IntPtr text, string string, UIntPtr length);
```

**SDL declaration**

extern SDL_DECLSPEC bool SDLCALL TTF_SetTextString(TTF_Text *text, const char *string, size_t length);

Set the UTF-8 text used by a text object. This function may cause the internal text representation to be rebuilt.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr text.Name) | $directionIntPtr | the `TTF.TTFText` to modify. |
| $(System.String string.Name) | $directionstring | the UTF-8 text to use, may be `null`. |
| $(UIntPtr length.Name) | $directionUIntPtr | the length of the text, in bytes, or 0 for `null` terminated text. |

**Returns**

`true` on success or `false` on failure; call `SDL.GetError` for more information.

**Thread safety**

This function should be called on the thread that created the text.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.SetTextString(System.IntPtr,System.String,System.UIntPtr)`

### `TTF.SetTextWrapWhitespaceVisible`

```csharp
public static bool SetTextWrapWhitespaceVisible(IntPtr text, bool visible);
```

**SDL declaration**

extern SDL_DECLSPEC bool SDLCALL TTF_SetTextWrapWhitespaceVisible(TTF_Text *text, bool visible);

Set whether whitespace should be visible when wrapping a text object.

If the whitespace is visible, it will take up space for purposes of alignment and wrapping. This is good for editing, but looks better when centered or aligned if whitespace around line wrapping is hidden. This defaults `false`.

This function may cause the internal text representation to be rebuilt.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr text.Name) | $directionIntPtr | the `TTF.TTFText` to modify. |
| $(Boolean visible.Name) | $directionbool | `true` to show whitespace when wrapping text, `false` to hide it. |

**Returns**

`true` on success or `false` on failure; call `SDL.GetError` for more information.

**Thread safety**

This function should be called on the thread that created the text.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.SetTextWrapWhitespaceVisible(System.IntPtr,System.Boolean)`

### `TTF.SetTextWrapWidth`

```csharp
public static bool SetTextWrapWidth(IntPtr text, int wrapWidth);
```

**SDL declaration**

extern SDL_DECLSPEC bool SDLCALL TTF_SetTextWrapWidth(TTF_Text *text, int wrap_width);

Set whether wrapping is enabled on a text object. This function may cause the internal text representation to be rebuilt.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr text.Name) | $directionIntPtr | the `TTF.TTFText` to modify. |
| $(Int32 wrapWidth.Name) | $directionint | the maximum width in pixels, 0 to wrap on newline characters. |

**Returns**

`true` on success or `false` on failure; call `SDL.GetError` for more information.

**Thread safety**

This function should be called on the thread that created the text.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.SetTextWrapWidth(System.IntPtr,System.Int32)`

### `TTF.StringToTag`

```csharp
public static uint StringToTag(string string);
```

**SDL declaration**

extern SDL_DECLSPEC Uint32 SDLCALL TTF_StringToTag(const char *string);

Convert from a 4 character string to a 32-bit tag.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(System.String string.Name) | $directionstring | the 4 character string to convert. |

**Returns**

the 32-bit representation of the string.

**Thread safety**

It is safe to call this function from any thread.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.StringToTag(System.String)`

### `TTF.TagToString`

```csharp
public static void TagToString(uint tag, out string string, UIntPtr size);
```

**SDL declaration**

extern SDL_DECLSPEC void SDLCALL TTF_TagToString(Uint32 tag, char *string, size_t size);

Convert from a 32-bit tag to a 4 character string.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(UInt32 tag.Name) | $directionuint | the 32-bit tag to convert. |
| $(System.String& string.Name) | $directionstring | a pointer filled in with the 4 character representation of the tag. |
| $(UIntPtr size.Name) | $directionUIntPtr | the size of the buffer pointed at by string, should be at least 4. |

**Thread safety**

It is safe to call this function from any thread.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.TagToString(System.UInt32,System.String@,System.UIntPtr)`

### `TTF.TextWrapWhitespaceVisible`

```csharp
public static bool TextWrapWhitespaceVisible(IntPtr text);
```

**SDL declaration**

extern SDL_DECLSPEC bool SDLCALL TTF_TextWrapWhitespaceVisible(TTF_Text *text);

Return whether whitespace is shown when wrapping a text object.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr text.Name) | $directionIntPtr | the `TTF.TTFText` to query. |

**Returns**

`true` if whitespace is shown when wrapping text, or `false` otherwise.

**Thread safety**

This function should be called on the thread that created the text.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.TextWrapWhitespaceVisible(System.IntPtr)`

### `TTF.UpdateText`

```csharp
public static bool UpdateText(IntPtr text);
```

**SDL declaration**

extern SDL_DECLSPEC bool SDLCALL TTF_UpdateText(TTF_Text *text);

Update the layout of a text object.

This is automatically done when the layout is requested or the text is rendered, but you can call this if you need more control over the timing of when the layout and text engine representation are updated.

**Parameters**

| Name | Type | Description |
|---|---|---|
| $(IntPtr text.Name) | $directionIntPtr | the `TTF.TTFText` to update. |

**Returns**

`true` on success or `false` on failure; call `SDL.GetError` for more information.

**Thread safety**

This function should be called on the thread that created the text.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.UpdateText(System.IntPtr)`

### `TTF.Version`

```csharp
public static int Version();
```

**SDL declaration**

extern SDL_DECLSPEC int SDLCALL TTF_Version(void);

This function gets the version of the dynamically linked SDL_ttf library.

**Returns**

SDL_ttf version.

**Thread safety**

It is safe to call this function from any thread.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.Version`

### `TTF.WasInit`

```csharp
public static int WasInit();
```

**SDL declaration**

extern SDL_DECLSPEC int SDLCALL TTF_WasInit(void);

Check if SDL_ttf is initialized.

This reports the number of times the library has been initialized by a call to `TTF.Init`, without a paired deinitialization request from `TTF.Quit`.

In short: if it's greater than zero, the library is currently initialized and ready to work. If zero, it is not initialized.

Despite the return value being a signed integer, this function should not return a negative number.

**Returns**

the current number of initialization calls, that need to eventually be paired with this many calls to `TTF.Quit`.

**Thread safety**

It is safe to call this function from any thread.

**Since:** This function is available since SDL_ttf 3.0.0.

**XML member id:** `M:SDL3.TTF.WasInit`
