Welcome to the SharpCooking wiki!

Biblioteca criada para facilitar o manuseio de Cookies, de forma rápida, prática e eficaz.

Segue abaixo usabilidade:

/// <summary>
/// Set a cookie value, replacing if exists or creating new one if not
/// </summary>
/// <param name="obj">Object to be stored (Any type)</param>
/// <param name="cookieKey">Key of the cookie</param>
/// <param name="expireMinutes">(OPTIONAL) Expiring time in minutes. If not set, it will use the global one (Default 60 minutes)</param>
SharpCooking.Cookies.SetCookie(object obj, string cookieKey, int expireMinutes = 0); 

/// <summary>
/// Set the default value for global cookies in MINUTES
/// </summary>
SharpCooking.Cookies.SetExpireTime(int minutes)

/// <summary>
/// Return a string[] containing all cookies inside Request
/// </summary>
/// <returns></returns>
SharpCooking.Cookies.GetCookieCollection()

/// <summary>
/// Return the serialized value for the given key
/// </summary>
/// <typeparam name="T"></typeparam>
/// <param name="cookieKey"></param>
/// <returns></returns>
SharpCooking.Cookies.GetCookie<T>(string cookieKey)

/// <summary>
/// Return primitive value as object, being necessary to do a implicit conversion on the value get
/// </summary>
/// <param name="cookieKey">Key of the cookie</param>
/// <returns></returns>
SharpCooking.Cookies.GetCookiePrimitiveType(string cookieKey)

/// <summary>
/// Remove cookie associated on the given key
/// </summary>
/// <param name="cookieKey"></param>
SharpCooking.Cookies.RemoveCookie(string cookieKey)