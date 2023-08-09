

## Sample State ##

```javascript
{
	entities: {
		users: {
			1: {
				id: 1,
				username: "test123",
				email: "test123@gmail.com",
			},
			2: {
				id: 2,
				username: "boba42",
				email: "boba42@gmail.com"
			}
		},
		spots: {
			1: {
				id: 1,
				user_id: 1,
				name: "Crystal Springs Park",
				address: "123 Fake St",
				city: 'Emerald Hills',
				state: 'California',
				zip_code: 94062,
				longitude: -12.123,
				latitude: 12.123, 
				capacity: 50,
				price: 40
			},
			2: {
				id: 2,
				user_id: 2,
				name: "Greenland by the Bay",
				address: "613 Bay St",
				city: 'Half Moon Bay',
				state: 'California',
				zip_code: 94019,
				longitude: -12.123,
				latitude: 12.123, 
				capacity: 20,
				price: 80
			}
		},
		bookings: {
			1: {
				id: 1,
				spot_id: 1,
				user_id: 2,
				num_guests: 4,
				price: 2880.00,
				start_date: "8/11/2023",
				end_date: "8/29/2023"
			},
			2: {
				id: 2,
				spot_id: 2,
				user_id: 1,
				num_guests: 2,
				price: 1280.00,
				start_date: "9/02/2023",
				end_date: "9/10/2023"
			}
		},
		reviews: {
			1: {
				id: 1,
				spot_id: 1,
				user_id: 2,
				date: "9/01/2023",
				rating: 4,
				body: "Overall great experience. Would recommend"
			}
		}
	}
	session: {
		currentUserId: 1
	},
	ui: {
		modal: true/false
	},
	errors: {
		userErrors: ["Invalid Username/Password"],
		bookingErrors: ["Not enough capacity at this spot"]
	}
}
```