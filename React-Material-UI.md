Sources:

- https://mui.com/material-ui/getting-started/
- Codevolution: https://www.youtube.com/playlist?list=PLC3y8-rFHvwh-K9mDlrrcDywl7CeVL2rO

### Questions

How do you add css styles to material UI components?

### Installation

https://mui.com/material-ui/getting-started/installation/

Please note that react and react-dom are peer dependencies, meaning you should ensure they are installed before installing Material UI.

```
"peerDependencies": {
  "react": "^17.0.0 || ^18.0.0",
  "react-dom": "^17.0.0 || ^18.0.0"
},

npm install @mui/material @emotion/react @emotion/styled
```

### Typography

for text

```JavaScript
import Typography from '@mui/material/Typography';

// body1 is the default variant
<Typography variant='h1'>My h1 heading text</Typography>
<Typography variant='h4' gutterBottom>My h4 heading text with bottom margin</Typography>
<Typography variant='subtitle1'>My subtitle1 text</Typography>
<Typography variant='subtitle2'>My subtitle2 text</Typography>
<Typography>My body1 text</Typography>
<Typography variant='body2'>My body2 text</Typography>
```

### Button

```JavaScript
import { Stack, Button, IconButton } from '@mui/material';
import SendIcon from '@mui/icons-material/Send';

<Stack spacing={2} direction='column'>
  <Button variant='text' onClick={() => alert('Clicked')}>Text</Button>
  <Button variant='contained'>Coloured button with white text</Button>
  <Button variant='outlined' color='primary' size='medium'>White button with coloured border</Button>
  <Button startIcon={<SendIcon />}>Send</Button>
  <Button endIcon={<SendIcon />}>Send</Button>
  <Button endIcon={<SendIcon />}>Send</Button>
  <IconButton aria-label='send'>
    <sendIcon />
  </IconButton>
</Stack>
// color can be primary (default), secondary, error warning, info, success, etc
// size can be small, medium (default), large
// startIcon puts icon before text, endIcon puts icon after text
// aria-label for accessibility
```

### ButtonGroup

```JavaScript
import { Stack, Button, ButtonGroup } from '@mui/material';

<ButtonGroup
  variant='contained'
  orientation='vertical'
  size='small'
  color='secondary'
  aria-label='alignment button group'
>
  <Button startIcon={<SendIcon />}>Send Top</Button>
  <Button endIcon={<SendIcon />}>Send Middle</Button>
  <Button endIcon={<SendIcon />}>Send Bottom</Button>
</ButtonGroup>

// buttons form a group where the only rounded corners are the top of the
//   top bottom and the bottom of the bottom button.
```

### ToggleButton and ToggleButtonGroup

```JavaScript
import { Stack, ToggleButton, ToggleButtonGroup } from '@mui/material';
import FormatBoldIcon from '@mui/icons-material/FormatBold';
import FormatItalicIcon from '@mui/icons-material/FormatItalic';

export const MuiButton = () => {
  const [formats, setFormats] = useState([])
  const handleFormatChange = (_event, updatedFormats) => { setFormats(updatedFormats) }

  return (
    <ToggleButtonGroup
      aria-label='text formatting'
      value={formats}
      onChange={handleFormatChange}
      color='secondary'
      size='medium'
    >
      <ToggleButton value='bold' aria-label='bold'><FormatBoldIcon /></ToggleButton>
      <ToggleButton value='italic' aria-label='italic'><FormatItalicIcon /></ToggleButton>
    </ToggleButtonGroup>
  )
}
```
### TextField

Input text with label embedded in the text field (moves to the top when text is inputted).

See for what label does: https://mui.com/material-ui/react-text-field/

```JavaScript
import { TextField, InputAdornment } from '@mui/material'

// InputAdorment is for prefixes/suffixes
<TextField
  label='Name'
  required
  helperText='I am text below the text field'
  value={value}
  onChange={e => setValue(e.target.value)}
  error={!value}
/>
<TextField label='Amount' InputProps={{
  startAdornment: <InputAdornment>$</InputAdornment>
}} />
<TextField label='Weight' InputProps={{
  endAdornment: <InputAdornment>kg</InputAdornment>
}} />
```

Select

```JavaScript
import { TextField, MenuItem } from '@mui/material'

export const MuiButton = () => {
  const [countries, setCountries] = useState([])
  const handleFormatChange = (e) => {
    const value = e.target.value;
    setCountries(typeof value === 'string' ? value.split(',') : value);
  }
  // InputAdorment is for prefixes/suffixes
  <TextField
    label='Select Country'
    select
    value={country}
    onChange={handleChange}
    fullWidth
    SelectProps={{multiple:true}}
  >
    <MenuItem value='IN'>India</MenuItem>
    <MenuItem value='US'>USA</MenuItem>
    <MenuItem value='AU'>Australia</MenuItem>
  </TextField>
// fullWidth expands select width to parent
```

### Radio

```JavaScript
import {
  FormControl,
  FormLabel,
  FormControlLabel,
  RadioGroup,
  Radio
} from '@mui/material'
```

