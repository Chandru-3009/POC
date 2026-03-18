# AI-Powered Claim Scrubbing Setup

This document explains how to set up the AI-powered claim scrubbing feature using OpenAI's GPT-4.

## Prerequisites

1. **OpenAI API Key**: You need an OpenAI API key to use this feature
   - Sign up at [OpenAI Platform](https://platform.openai.com/)
   - Create an API key at [OpenAI API Keys](https://platform.openai.com/api-keys)

## Setup Instructions

### 1. Create Environment File

Create a `.env.local` file in your project root with the following content:

```bash
# OpenAI API Configuration
REACT_APP_OPENAI_API_KEY=your_actual_openai_api_key_here
```

**Important**: Replace `your_actual_openai_api_key_here` with your actual OpenAI API key.

### 2. Environment File Security

- **Never commit** `.env.local` to version control
- The file is already included in `.gitignore`
- Keep your API key secure and private

### 3. API Key Format

Your OpenAI API key should look like: `sk-...` (starts with "sk-")

## How It Works

### AI Scrubber Component

The `ClaimScrubber` component provides:

1. **CPT Code Validation**: Validates each CPT code using OpenAI's GPT-4
2. **Official Descriptions**: Retrieves official CPT code descriptions
3. **Error Handling**: Comprehensive error handling for API failures
4. **Loading States**: Visual feedback during API calls
5. **Results Display**: Clean UI showing validation results

### API Integration

- **Endpoint**: `https://api.openai.com/v1/chat/completions`
- **Model**: `gpt-4o-mini` (cost-effective option)
- **Authentication**: Bearer token with your API key
- **Response Format**: JSON with CPT code and description

### Usage

1. **Navigate** to any claim details page
2. **Scroll down** to the "Actions" section
3. **Click** "Scrub Claim with AI" button
4. **Wait** for AI validation (shows loading spinner)
5. **Review** the validation results

## Features

### ✅ What's Included

- **Multiple CPT Codes**: Validates all CPT codes in a claim
- **Official Descriptions**: Gets official CPT code descriptions
- **Error Handling**: Handles API failures gracefully
- **Loading States**: Visual feedback during processing
- **Retry Functionality**: Retry failed validations
- **Status Summary**: Shows validation summary
- **Auto-Status Update**: Marks claim as "Scrubbed" if all codes are valid

### 🔧 Technical Details

- **React Hooks**: Uses `useState` for state management
- **Async/Await**: Modern JavaScript for API calls
- **Error Boundaries**: Comprehensive error handling
- **Responsive Design**: Works on all screen sizes
- **Accessibility**: Proper ARIA labels and keyboard navigation

## Troubleshooting

### Common Issues

1. **"OpenAI API key not found"**
   - Check your `.env.local` file exists
   - Verify the key is named `REACT_APP_OPENAI_API_KEY`
   - Restart your development server after adding the key

2. **"OpenAI API error: 401"**
   - Your API key is invalid or expired
   - Generate a new API key from OpenAI Platform

3. **"OpenAI API error: 429"**
   - You've exceeded your API rate limit
   - Check your OpenAI usage dashboard

4. **"Failed to parse JSON response"**
   - OpenAI returned an unexpected response format
   - Try again or check OpenAI service status

### API Costs

- **gpt-4o-mini**: ~$0.15 per 1M input tokens, ~$0.60 per 1M output tokens
- **Typical cost**: Less than $0.01 per claim validation
- **Monitor usage**: Check your OpenAI dashboard for usage and costs

## Security Notes

- **API Key Security**: Never expose your API key in client-side code
- **Environment Variables**: Use `REACT_APP_` prefix for client-side access
- **Rate Limiting**: Consider implementing rate limiting for production use
- **Error Messages**: Don't expose sensitive information in error messages

## Support

If you encounter issues:

1. Check the browser console for error messages
2. Verify your API key is correct
3. Check your OpenAI account for usage limits
4. Ensure you have sufficient API credits

## Example Usage

```javascript
// The component automatically handles:
// 1. API key validation
// 2. Multiple CPT code processing
// 3. Error handling and retry logic
// 4. Results display and status updates

<ClaimScrubber 
  cptCodes={['99213', '99214']} 
  onScrubComplete={(results) => {
    console.log('Validation complete:', results);
  }}
/>
```
