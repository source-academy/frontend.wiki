- The wiki page on Source Mode can be referred to [here](https://github.com/source-academy/js-slang/wiki/Ace-Mode). The source mode provides customized support to the cadet-frontend Ace Editor. This wiki will describe how the Source Mode integrates with the Ace Editor.

<br>

<br>

## Usage

- To use source mode, we need to import it from the [js-slang](https://github.com/source-academy/js-slang) library and call it inside the AceEditor call-back method. The following code can be found inside [Editor.jsx](https://github.com/source-academy/cadet-frontend/blob/sa_2021/src/components/workspace/Editor.tsx).

  ```javascript
  import { HighlightRulesSelector, ModeSelector } from 'js-slang/dist/editors/ace/modes/source';
  
  // For react-ace, we need to import AceEditor from its library
  import AceEditor from 'react-ace';
  
  
  // using react-ace to call AceEditor and supply the source mode as a parameter to it
  render() {
    return (
      <AceEditor
      className="react-ace"
      mode={this.chapterNo()} // select according to props.sourceChapter
      />
  	)
  }
  ```

  <br>

  <br>

  The `chapterNo()`  is a method to return the source mode of the corresponding source chapter.

  ```javascript
    // chapter selector used to choose the correct source mode
    public chapterNo = () => {
      let chapter = this.props.sourceChapter;
      if (chapter === undefined) {
        chapter = 1;
      }
      HighlightRulesSelector(chapter);
      ModeSelector(chapter);
      return 'source' + chapter.toString();
    };
  ```

  <br>

  <br>

- The source mode is a subset of Ace modes. So we can use all the built-in functions provided by the ace library. For more information, check out [ace](https://ace.c9.io/) and [react-ace](https://github.com/securingsincity/react-ace).

<br>

<br>

- js-slang provides customized theme for the editor as well. We can import it from js-slang as well. The importing method is demonstrated in the following code:

  ```javascript
  import 'js-slang/dist/editors/ace/theme/source';
  
  // using react-ace to call AceEditor and supply the source mode as a parameter to it
  render() {
    return (
      <AceEditor
      className="react-ace"
      mode={this.chapterNo()} // select according to props.sourceChapter
  		theme="source" // call source theme here
      />
  	)
  }
  ```

<br>

<br>

## Authors

```
Zhou Zijian
Hopefully more can join.
```



