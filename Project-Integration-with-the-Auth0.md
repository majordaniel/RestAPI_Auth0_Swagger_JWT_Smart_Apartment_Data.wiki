**Project Integration with the Auth0**

The Project Integration with the Auth0 starts with some configurations on the **Start.cs** file of the ASP.NET Core API project
Add this to the **configureservices **method:


    services.AddSwaggerGen(swagger =>
            {
                //This is to generate the Default UI of Swagger Documentation
                swagger.SwaggerDoc("v1", new OpenApiInfo
                {
                    Version = "v1",
                    Title = "Welcome: Smart Apartment Data API Bank (Auth0 + JWT + Swagger + .NET Core 3.1)",
                    Description = "This is a Boiler Plate design for Smart Apartment Data for API endpoints Implementation using <span><h3>Auth0</h3><span> +<b> JWT + Swagger + .NET Core 3.1</br></span>",
                         Contact = new OpenApiContact
                         {
                             Name = "Ogwu Daniel Ifeanyichukwu",
                             Email = "ogwu.daniel.ifeanyichukwu@gmail.com",
                             Url = new Uri("https://asp.net/"),
                             
                         }
                });
                // To Enable authorization using Swagger (JWT)
                swagger.AddSecurityDefinition("Bearer", new OpenApiSecurityScheme()
                {
                    Name = "Authorization",
                    Type = SecuritySchemeType.ApiKey,
                    Scheme = "Bearer",
                    BearerFormat = "JWT",
                    In = ParameterLocation.Header,
                    Description = "JWT Authorization header using the Bearer scheme Login with the SignIn Endpoint to get your token. \r\n\r\n Enter 'Bearer' [space] and then your token in the text input below.\r\n\r\nExample: \"Bearer 12345abcdef\"",
                });
                swagger.AddSecurityRequirement(new OpenApiSecurityRequirement
                {
                    {
                          new OpenApiSecurityScheme
                            {
                                Reference = new OpenApiReference
                                {
                                    Type = ReferenceType.SecurityScheme,
                                    Id = "Bearer"
                                }
                            },
                            new string[] {}

                    }
                });
            });
            services.AddAuthentication(option =>
            {
                option.DefaultAuthenticateScheme = JwtBearerDefaults.AuthenticationScheme;
                option.DefaultChallengeScheme = JwtBearerDefaults.AuthenticationScheme;

            }).AddJwtBearer(options =>
            {
                options.TokenValidationParameters = new TokenValidationParameters
                {
                    ValidateIssuer = true,
                    ValidateAudience = true,
                    ValidateLifetime = false,
                    ValidateIssuerSigningKey = true,
                    ValidIssuer = Configuration["Jwt:Issuer"],
                    ValidAudience = Configuration["Jwt:Issuer"],
                    IssuerSigningKey = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(Configuration["Jwt:Key"])) //Configuration["JwtToken:SecretKey"]
                };
            });






Then on the **Configure **Method add this



              app.UseSwagger();
            app.UseSwaggerUI(c =>
            {
                c.SwaggerEndpoint("/swagger/v1/swagger.json", "Smart Apartment Data API v1");

            });
          //  app.UseHttpsRedirection();

            app.UseRouting();

            app.UseAuthentication();

            app.UseAuthorization();




On the AppSettings.Json add this

            "Jwt": {
            "Key": "Smart Apartment Data",
            "Issuer": "https://localhost:44386",
           "TokenExpiration": "3"
                  },
            "Auth0": {
           "domain": "herotechng.us.auth0.com",
         "audience": "https://localhost:44386/",
           "client_id": "ixxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
         "client_secret": "ixxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
       "connection": "EmployeeDirDB",
            "grant_type": "password"
            },


These are the Auth0 parameters gotten after the Tenancy profiling