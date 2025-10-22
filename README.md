{
  "name": "Weekly Blog to Social Media Automation",
  "nodes": [
    {
      "parameters": {
        "rule": {
          "interval": [
            {
              "field": "weeks"
            }
          ]
        }
      },
      "name": "Schedule Trigger - Every Monday 9AM",
      "type": "n8n-nodes-base.scheduleTrigger",
      "typeVersion": 1,
      "position": [
        -1040,
        -128
      ],
      "id": "87d7edb6-67d8-4ed2-ad36-8bb905b11a5c"
    },
    {
      "parameters": {
        "documentId": {
          "__rl": true,
          "value": "1Cu1pAfCzVr7KzdOn5LbMBDEOnDDpW-ZDqSJluvdZ2kk",
          "mode": "list",
          "cachedResultName": "Nov_Ideas",
          "cachedResultUrl": "https://docs.google.com/spreadsheets/d/1Cu1pAfCzVr7KzdOn5LbMBDEOnDDpW-ZDqSJluvdZ2kk/edit?usp=drivesdk"
        },
        "sheetName": {
          "__rl": true,
          "value": "gid=0",
          "mode": "list",
          "cachedResultName": "Nov_IDEAS",
          "cachedResultUrl": "https://docs.google.com/spreadsheets/d/1Cu1pAfCzVr7KzdOn5LbMBDEOnDDpW-ZDqSJluvdZ2kk/edit#gid=0"
        },
        "options": {}
      },
      "name": "Google Sheets - Get Weekly Ideas",
      "type": "n8n-nodes-base.googleSheets",
      "typeVersion": 4,
      "position": [
        -832,
        -128
      ],
      "id": "20bb49e7-c8dd-4c1d-849b-13a776ece162",
      "credentials": {
        "googleSheetsOAuth2Api": {
          "id": "yzoGIb5wMRu2BCMy",
          "name": "HASMAJ_Googlesheet"
        }
      }
    },
    {
      "parameters": {
        "conditions": {
          "string": [
            {
              "value1": "={{$json['Week']}}",
              "operation": "contains",
              "value2": "={{$now.format('W')}}"
            },
            {
              "value1": "={{$json['Status']}}",
              "operation": "notEqual",
              "value2": "Published"
            }
          ]
        }
      },
      "name": "Filter - This Week & Unpublished",
      "type": "n8n-nodes-base.filter",
      "typeVersion": 1,
      "position": [
        -640,
        -128
      ],
      "id": "00749ab4-ff96-481a-afdf-449b252b8311"
    },
    {
      "parameters": {
        "model": "claude-sonnet-4-20250514",
        "options": {
          "temperature": 0.7
        }
      },
      "name": "Claude AI - Generate Blog Content",
      "type": "@n8n/n8n-nodes-langchain.lmChatAnthropic",
      "typeVersion": 1,
      "position": [
        -432,
        -128
      ],
      "id": "93e570d1-013a-49bd-9204-44885bb5ab43",
      "credentials": {
        "anthropicApi": {
          "id": "8ecj2heIZNH7T7un",
          "name": "Anthropic account 3"
        }
      }
    },
    {
      "parameters": {
        "jsCode": "const response = $input.first().json;\nconst parsed = JSON.parse(response.output);\n\nreturn {\n  json: {\n    title: parsed.title,\n    metaDescription: parsed.metaDescription,\n    content: parsed.content,\n    visualizations: parsed.visualizations,\n    originalTopic: $('Google Sheets - Get Weekly Ideas').first().json.Topic\n  }\n};"
      },
      "name": "Parse Blog Content",
      "type": "n8n-nodes-base.code",
      "typeVersion": 2,
      "position": [
        -240,
        -128
      ],
      "id": "7b3c0091-a4b3-42c1-b4fa-a15ff1da762f"
    },
    {
      "parameters": {
        "model": "dall-e-3",
        "prompt": "=Create a professional infographic header image for a blog post titled: {{$json['title']}}. Style: modern, clean, professional, tech-focused. Include relevant icons and data visualization elements. High quality, 1792x1024px.",
        "options": {},
        "requestOptions": {}
      },
      "name": "OpenAI DALL-E - Generate Header Image",
      "type": "n8n-nodes-base.openAi",
      "typeVersion": 1,
      "position": [
        -32,
        -224
      ],
      "id": "e684213a-6b5e-4e75-aa7a-58ed9eb70c70"
    },
    {
      "parameters": {
        "method": "POST",
        "url": "https://quickchart.io/chart",
        "sendBody": true,
        "bodyParameters": {
          "parameters": [
            {
              "name": "chart",
              "value": "={{JSON.stringify({\n  type: $json.visualizations[0].chartType,\n  data: {\n    labels: $json.visualizations[0].labels,\n    datasets: [{\n      label: $json.visualizations[0].title,\n      data: $json.visualizations[0].data,\n      backgroundColor: ['#FF6384', '#36A2EB', '#FFCE56', '#4BC0C0', '#9966FF']\n    }]\n  },\n  options: {\n    responsive: true,\n    plugins: {\n      title: {\n        display: true,\n        text: $json.visualizations[0].title\n      }\n    }\n  }\n})}}"
            },
            {
              "name": "width",
              "value": "800"
            },
            {
              "name": "height",
              "value": "600"
            }
          ]
        },
        "options": {}
      },
      "name": "QuickChart - Generate Infographics",
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4.1,
      "position": [
        -32,
        -128
      ],
      "id": "3ff2e38a-00b4-4ec3-9ddc-662424097b15"
    },
    {
      "parameters": {
        "title": "={{$json['title']}}",
        "additionalFields": {}
      },
      "name": "WordPress - Create Blog Post",
      "type": "n8n-nodes-base.wordpress",
      "typeVersion": 1,
      "position": [
        192,
        -208
      ],
      "id": "b5023cf1-4aeb-4a3d-b8ba-865732d46e00"
    },
    {
      "parameters": {
        "model": "gpt-4-turbo",
        "prompt": "=Create a 60-second video script based on this blog post:\n\nTitle: {{$json['title']}}\nContent: {{$json['content'].substring(0, 1000)}}...\n\nCreate:\n1. Hook (5 seconds)\n2. 3 main points (15 seconds each)\n3. Call to action (5 seconds)\n\nFormat as JSON with: scenes array, each with text, duration, visualSuggestion",
        "options": {
          "maxTokens": 1000
        },
        "requestOptions": {}
      },
      "name": "OpenAI - Generate Video Script",
      "type": "n8n-nodes-base.openAi",
      "typeVersion": 1,
      "position": [
        -32,
        -32
      ],
      "id": "5b544848-bab2-491a-8d0f-741fef740b46"
    },
    {
      "parameters": {
        "method": "POST",
        "url": "https://api.synthesia.io/v2/videos",
        "authentication": "genericCredentialType",
        "sendHeaders": true,
        "headerParameters": {
          "parameters": [
            {
              "name": "Authorization",
              "value": "=Bearer {{$credentials.apiKey}}"
            }
          ]
        },
        "sendBody": true,
        "bodyParameters": {
          "parameters": [
            {
              "name": "test",
              "value": "false"
            },
            {
              "name": "input",
              "value": "={{JSON.stringify([{\n  avatarSettings: {\n    horizontalAlign: 'center',\n    scale: 1,\n    style: 'rectangular',\n    seamless: false\n  },\n  backgroundSettings: {\n    videoSettings: {\n      shortBackgroundContentMatchMode: 'freeze',\n      longBackgroundContentMatchMode: 'trim'\n    }\n  },\n  avatar: 'anna_costume1_cameraA',\n  background: 'green_screen',\n  scriptText: $json.script\n}])}}"
            },
            {
              "name": "title",
              "value": "={{$('Parse Blog Content').first().json.title}}"
            }
          ]
        },
        "options": {}
      },
      "name": "Synthesia - Create AI Video",
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4.1,
      "position": [
        176,
        32
      ],
      "id": "46a6a991-10d3-4d48-b94c-8f5eafe9ada4"
    },
    {
      "parameters": {
        "method": "POST",
        "url": "https://www.googleapis.com/upload/youtube/v3/videos?part=snippet,status",
        "authentication": "oAuth2",
        "sendBody": true,
        "bodyParameters": {
          "parameters": [
            {
              "name": "snippet",
              "value": "={{JSON.stringify({\n  title: $('Parse Blog Content').first().json.title,\n  description: $('Parse Blog Content').first().json.metaDescription + '\\n\\nRead full blog: ' + $('WordPress - Create Blog Post').first().json.link,\n  tags: $('Google Sheets - Get Weekly Ideas').first().json.Keywords.split(','),\n  categoryId: '22'\n})}}"
            },
            {
              "name": "status",
              "value": "{\"privacyStatus\": \"public\"}"
            }
          ]
        },
        "options": {}
      },
      "name": "YouTube - Upload Video",
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4.1,
      "position": [
        368,
        -32
      ],
      "id": "0000f857-505e-4cb5-bf57-116ff905ecd4"
    },
    {
      "parameters": {
        "text": "=🎬 New blog post is live!\n\n{{$('Parse Blog Content').first().json.title}}\n\n{{$('Parse Blog Content').first().json.metaDescription}}\n\n📖 Read more: {{$('WordPress - Create Blog Post').first().json.link}}\n🎥 Watch: {{$('YouTube - Upload Video').first().json.id}}\n\n#ContentMarketing #BlogPost #DigitalMarketing",
        "additionalFields": {}
      },
      "name": "Twitter - Post Tweet",
      "type": "n8n-nodes-base.twitter",
      "typeVersion": 2,
      "position": [
        592,
        -240
      ],
      "id": "6146ee44-3541-49fe-a09f-7881e5012efe"
    },
    {
      "parameters": {
        "authentication": "oAuth2",
        "text": "=📊 Just published: {{$('Parse Blog Content').first().json.title}}\n\n{{$('Parse Blog Content').first().json.metaDescription}}\n\nCheck out the full article with infographics and insights:\n{{$('WordPress - Create Blog Post').first().json.link}}\n\n#Blog #Content #Marketing #Business",
        "additionalFields": {
          "visibility": "public"
        }
      },
      "name": "LinkedIn - Share Post",
      "type": "n8n-nodes-base.linkedIn",
      "typeVersion": 1,
      "position": [
        576,
        80
      ],
      "id": "ccea4620-7105-4c8f-a24c-8d80d4bea9f1"
    },
    {
      "parameters": {
        "operation": "update",
        "documentId": {
          "__rl": true,
          "mode": "list",
          "value": ""
        },
        "sheetName": {
          "__rl": true,
          "mode": "list",
          "value": ""
        }
      },
      "name": "Google Sheets - Update Status",
      "type": "n8n-nodes-base.googleSheets",
      "typeVersion": 4,
      "position": [
        768,
        48
      ],
      "id": "f6486e3b-a51b-492d-8a69-dc913c681045"
    },
    {
      "parameters": {
        "fromEmail": "your-email@domain.com",
        "toEmail": "team@domain.com",
        "subject": "=✅ Weekly Blog Published: {{$('Parse Blog Content').first().json.title}}",
        "emailFormat": "html",
        "options": {}
      },
      "name": "Send Notification Email",
      "type": "n8n-nodes-base.emailSend",
      "typeVersion": 2,
      "position": [
        768,
        -128
      ],
      "id": "14154fb9-0523-4259-a5b4-bfaa2f3aeca2",
      "webhookId": "5e169554-dea5-4bc0-a336-1c7ecf12f0cc"
    }
  ],
  "pinData": {},
  "connections": {
    "Schedule Trigger - Every Monday 9AM": {
      "main": [
        [
          {
            "node": "Google Sheets - Get Weekly Ideas",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Google Sheets - Get Weekly Ideas": {
      "main": [
        [
          {
            "node": "Filter - This Week & Unpublished",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Parse Blog Content": {
      "main": [
        [
          {
            "node": "OpenAI DALL-E - Generate Header Image",
            "type": "main",
            "index": 0
          },
          {
            "node": "QuickChart - Generate Infographics",
            "type": "main",
            "index": 0
          },
          {
            "node": "OpenAI - Generate Video Script",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "OpenAI DALL-E - Generate Header Image": {
      "main": [
        [
          {
            "node": "WordPress - Create Blog Post",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "QuickChart - Generate Infographics": {
      "main": [
        [
          {
            "node": "WordPress - Create Blog Post",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "WordPress - Create Blog Post": {
      "main": [
        [
          {
            "node": "Twitter - Post Tweet",
            "type": "main",
            "index": 0
          },
          {
            "node": "Send Notification Email",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "OpenAI - Generate Video Script": {
      "main": [
        [
          {
            "node": "Synthesia - Create AI Video",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Synthesia - Create AI Video": {
      "main": [
        [
          {
            "node": "YouTube - Upload Video",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Twitter - Post Tweet": {
      "main": [
        [
          {
            "node": "Google Sheets - Update Status",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "LinkedIn - Share Post": {
      "main": [
        [
          {
            "node": "Google Sheets - Update Status",
            "type": "main",
            "index": 0
          }
        ]
      ]
    }
  },
  "active": false,
  "settings": {
    "executionOrder": "v1"
  },
  "versionId": "09496ba2-8fa1-414a-ab4a-822cf1d6c0d6",
  "meta": {
    "instanceId": "0db8cee252507d3f7774c37857b0ca046750f40b256f99cdcd858819d65b4a12"
  },
  "id": "HZ3D7sRS0rzr9UU3",
  "tags": []
}
