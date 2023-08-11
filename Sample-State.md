

## Sample State ##

```javascript
state :{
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
				zipCode: 94062,
				longitude: -12.123,
				latitude: 12.123, 
				capacity: 50,
				price: 40,
				images: ['image1Url', 'image2Url', 'image3Url', 'image4Url', 'image5Url'],
			},
			2: {
				id: 2,
				userId: 2,
				name: "Greenland by the Bay",
				address: "613 Bay St",
				city: 'Half Moon Bay',
				state: 'California',
				zipCode: 94019,
				longitude: -12.123,
				latitude: 12.123, 
				capacity: 20,
				price: 80,
				images: ['image1Url', 'image2Url', 'image3Url', 'image4Url', 'image5Url']
			}
		},
		bookings: {
			1: {
				id: 1,
				spotId: 1,
				userId: 2,
				numGuests: 4,
				price: 2880.00,
				startDate: "8/11/2023",
				endDate: "8/29/2023"
			},
			2: {
				id: 2,
				spotId: 2,
				userId: 1,
				numGuests: 2,
				price: 1280.00,
				startDate: "9/02/2023",
				endDate: "9/10/2023"
			}
		},
		reviews: {
			1: {
				id: 1,
				spotId: 1,
				userId: 2,
				date: "9/01/2023",
				rating: 4,
				body: "Overall great experience. Would recommend"
			}
		}
		spotAmenities: {
			1: {
				id: 1,
				spotId: 1,
				amenitiesId: 1
			},
			2: {
				id: 2,
				spotId: 1,
				amenitiesId: 2
			},
			3: {
				id: 3,
				spotId: 1,
				amenitiesId: 4
			},
			4: {
				id: 3,
				spotId: 2,
				amenitiesId: 1
			}
			5: {
				id: 4,
				spotId: 2,
				amenitiesId: 4
			}
		}
		amenities: {
			1: {
				id: 1,
				name: toilet
			}
			2: {
				id: 2,
				name: campfire
			}
			3: {
				id: 3,
				name: picnicTable
			}
			4: {
				id: 4,
				name: shower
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