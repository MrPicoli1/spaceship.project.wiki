# Controllers
## User

Implements a Login(work in progress), Post User, Put Info user, Put Login User and Delete User

` 
 [HttpPost("login")]
 [ProducesResponseType(StatusCodes.Status201Created)]
 public async Task<IActionResult> Login([FromBody] LoginModel model)
 {
     return Ok();
 }
[HttpPost]
[ProducesResponseType(StatusCodes.Status200OK)]
public async Task<IActionResult> PostUser([FromBody] UserModel model)
{

    var user = await _userService.AddUserAsync(model);

    if (user.Notifications.Any())
    {
        return BadRequest(user?.Notifications);
    }

    return Ok();
}
 [HttpPut("info")]
 [ProducesResponseType(StatusCodes.Status204NoContent)]
 public async Task<IActionResult> PutInfoUser([FromBody] UpdateInfoModel model)
 {

     var user = await _userService.UpdateInfoUserAsync(model);

     if (user == null)
     {
         return BadRequest("User not found");
     }

     if (user.Notifications.Any())
     {
         return BadRequest(user.Notifications);
     }

     return NoContent();
 }
[HttpPut("login")]
[ProducesResponseType(StatusCodes.Status204NoContent)]
public async Task<IActionResult> PutLoginUser([FromBody] UpdateLoginModel model)
{

    var user = await _userService.UpdateLoginUserAsync(model);

    if (user == null)
    {
        return BadRequest("User not found");
    }

    if (user.Notifications.Any())
    {
        return BadRequest(user.Notifications);
    }

    return NoContent();
}
 [HttpDelete("{id}")]
 [ProducesResponseType(StatusCodes.Status204NoContent)]
 public async Task<IActionResult> DeleteUser([FromRoute] Guid id)
 {

     var  deleted = await _userService.DeleteUserAsync(id);

     if(deleted)
     return NoContent();

     return BadRequest();
     
 }
`

## Spaceship

## Mission
