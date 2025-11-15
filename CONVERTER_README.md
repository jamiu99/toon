# JSON to TOON Converter - Web Tool

🚀 **A free, privacy-focused online tool to convert JSON to TOON format and reduce AI token usage by 30-60%**

## What's Included

This is a complete single-file web application (`json-to-toon-converter.html`) that converts JSON data to the TOON (Token-Oriented Object Notation) format.

## Features

✅ **Zero Dependencies** - Pure HTML, CSS, and JavaScript
✅ **Privacy First** - All processing happens in your browser, no data sent to servers
✅ **Auto JSON Extraction** - Automatically finds and extracts JSON from AI conversations
✅ **Real-time Conversion** - Convert as you type with debounced auto-conversion
✅ **Token Statistics** - See exactly how many tokens you save
✅ **6 Example Use Cases** - Click to load different example scenarios
✅ **Copy & Download** - Easy export of converted TOON format
✅ **SEO Optimized** - Professional landing page with meta tags and schema.org markup
✅ **Responsive Design** - Works perfectly on desktop, tablet, and mobile

## How to Use

### Option 1: Open Locally
Simply open `json-to-toon-converter.html` in any modern web browser.

### Option 2: Deploy to Web
Upload `json-to-toon-converter.html` to any web hosting service:
- GitHub Pages
- Netlify
- Vercel
- AWS S3
- Or any static hosting provider

No build process or server-side code required!

## Usage Instructions

1. **Paste Your Data**
   - Paste JSON directly into the input area, OR
   - Paste an entire AI conversation containing JSON

2. **Auto-Convert**
   - The tool automatically extracts JSON and converts it
   - Or click the "Convert →" button manually

3. **View Results**
   - See the TOON format in the output area
   - View token savings statistics below

4. **Export**
   - Click "📋 Copy" to copy to clipboard
   - Click "⬇ Download" to save as a `.toon` file

## Example Use Cases (Built-in)

Click any example card in the web interface to try:

1. **Simple Object** - Basic user profile data
2. **Tabular Data** - Product lists (shows biggest token savings!)
3. **Nested Objects** - Complex configuration data
4. **AI Conversation** - Extract JSON from chat responses
5. **Mixed Array** - Arrays with varying object structures
6. **API Response** - Real-world API response format

## Code Architecture

The JavaScript is organized into clean, separated modules:

### Module 1: Constants
- Defines all string literals and default values

### Module 2: Type Guards & Utilities
- `TypeGuards` - Type checking functions for JSON values

### Module 3: JSON Extractor
- `JSONExtractor.extractJSON()` - Finds JSON in any text
- `JSONExtractor.getBestJSON()` - Selects the most relevant JSON

### Module 4: Normalize
- `Normalize.normalizeValue()` - Converts any JavaScript value to JSON-compatible format

### Module 5: Primitives Encoder
- `PrimitivesEncoder.encodePrimitive()` - Encodes primitive values
- `PrimitivesEncoder.encodeStringLiteral()` - Smart string quoting
- `PrimitivesEncoder.encodeKey()` - Object key encoding
- `PrimitivesEncoder.formatHeader()` - Array/table header formatting

### Module 6: Line Writer
- `LineWriter` class - Manages indented output generation

### Module 7: Encoders
- `Encoders.encodeValue()` - Main encoding entry point
- `Encoders.encodeObject()` - Object encoding
- `Encoders.encodeArray()` - Array encoding with format detection
- `Encoders.encodeArrayOfObjectsAsTabular()` - Tabular format (biggest savings!)
- `Encoders.detectTabularHeader()` - Checks if array can use tabular format

### Module 8: Main Converter
- `TOONConverter.convert()` - Main conversion function
- `TOONConverter.convertFromText()` - Convert from text with auto JSON extraction

### Module 9: Token Counter
- `TokenCounter.estimateTokens()` - Estimates token count
- `TokenCounter.calculateSavings()` - Calculates savings statistics

### Module 10: UI Controller
- `UIController` - Manages all user interface interactions
- Event handlers for buttons, auto-conversion, examples

## What is TOON Format?

**TOON (Token-Oriented Object Notation)** is a compact format designed to reduce token usage when passing structured data to Large Language Models like GPT-4, Claude, Gemini, etc.

### Key Benefits

- **30-60% Token Reduction** - Especially for tabular data
- **Human Readable** - Easy to read and understand
- **LLM Compatible** - AI models understand it naturally
- **Preserves Structure** - No data loss during conversion

### How It Saves Tokens

1. **Tabular Format** - For uniform arrays of objects, declares fields once:
   ```
   users[3]{id,name,email}:
     1,Alice,alice@example.com
     2,Bob,bob@example.com
     3,Charlie,charlie@example.com
   ```

2. **Minimal Quoting** - Only quotes when necessary:
   ```
   name: Alice     (not "Alice")
   email: test@example.com
   ```

3. **Indentation Instead of Braces** - Like YAML:
   ```
   server:
     host: api.example.com
     port: 8080
   ```

4. **Explicit Length Markers** - Arrays show `[N]` for validation

## SEO Features

The web tool includes professional SEO optimization:

- ✅ Semantic HTML5 structure
- ✅ Meta description and keywords
- ✅ Open Graph tags for social sharing
- ✅ Twitter Card metadata
- ✅ Schema.org structured data (WebApplication)
- ✅ Mobile-responsive viewport
- ✅ Fast loading (single file, no external dependencies)

## Browser Compatibility

Works in all modern browsers:
- Chrome/Edge 90+
- Firefox 88+
- Safari 14+
- Opera 76+

## Performance

- **File Size**: ~52KB (single HTML file)
- **Load Time**: Instant (no external resources)
- **Processing**: Real-time conversion in browser
- **Privacy**: Zero network requests for conversion

## Customization

You can easily customize the tool by editing the HTML file:

- **Colors**: Modify CSS variables in `:root`
- **Examples**: Update the `getExamples()` function
- **Styling**: Edit the `<style>` section
- **Functionality**: Modify the JavaScript modules

## Contributing

This tool is based on the TOON specification from the main repository. To suggest improvements:

1. Test changes locally in the HTML file
2. Ensure all modules remain independent
3. Maintain zero external dependencies
4. Keep SEO optimization intact

## License

This tool uses the same license as the parent TOON project.

## Support

For questions about:
- **TOON Format**: See the main repository documentation
- **This Web Tool**: Check the inline code comments
- **Bugs**: Test in the browser console for JavaScript errors

## Deployment Checklist

When deploying to production:

- [ ] Test all 6 example cases
- [ ] Verify copy/download functionality
- [ ] Test on mobile devices
- [ ] Check browser console for errors
- [ ] Validate HTML/CSS
- [ ] Test with various JSON inputs
- [ ] Verify token counting accuracy
- [ ] Check responsive design breakpoints

## File Structure

```
json-to-toon-converter.html (52KB)
├── HTML Structure
│   ├── SEO Meta Tags
│   ├── Open Graph Tags
│   └── Schema.org Markup
├── CSS Styling
│   ├── CSS Variables
│   ├── Responsive Grid
│   └── Animations
└── JavaScript Modules
    ├── Constants
    ├── Type Guards
    ├── JSON Extractor
    ├── Normalize
    ├── Primitives Encoder
    ├── Line Writer
    ├── Encoders
    ├── Main Converter
    ├── Token Counter
    └── UI Controller
```

## Examples of Token Savings

### Example 1: Tabular Data (55% savings)

**JSON (145 tokens)**
```json
{
  "products": [
    {"sku": "A1", "name": "Laptop", "price": 999.99},
    {"sku": "B2", "name": "Mouse", "price": 29.99},
    {"sku": "C3", "name": "Keyboard", "price": 79.99}
  ]
}
```

**TOON (65 tokens)**
```
products[3]{sku,name,price}:
  A1,Laptop,999.99
  B2,Mouse,29.99
  C3,Keyboard,79.99
```

### Example 2: Simple Object (35% savings)

**JSON (78 tokens)**
```json
{
  "id": 123,
  "name": "Alice Johnson",
  "email": "alice@example.com",
  "active": true
}
```

**TOON (51 tokens)**
```
id: 123
name: Alice Johnson
email: alice@example.com
active: true
```

---

**Ready to save tokens? Open `json-to-toon-converter.html` in your browser and start converting!** 🎉
